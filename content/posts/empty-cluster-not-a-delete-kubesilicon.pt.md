---
title: "Cluster vazio não é exclusão: como meu daemon podia apagar os discos das VMs"
date: 2026-12-28
description: "O KubeSilicon v0.6.0 amarra o estado a um cluster, então recriar o kind não custa mais os discos das VMs. E mais: sandbox de jobs mais fechado, um checksum de imagem que dava para contornar e binários na release."
cover: /images/covers/kubesilicon-empty-cluster.webp
readingTime: "6"
katex: false
mermaid: false
draft: false
slug: empty-cluster-not-a-delete-kubesilicon
tags: ['kubernetes', 'kubevirt', 'kubesilicon', 'apple-silicon', 'macos', 'virtualization']
categories: ['kubernetes']
---

Depois do [último post](/pt/posts/two-daemons-one-disk-kubesilicon/) deixei o KubeSilicon parado por um mês. Na volta, revisei o projeto inteiro atrás de bugs antes de criar qualquer coisa nova. O pior deles estava no desenho, não em um caso raro.

## Um objeto que não está lá

O `kubesilicond` roda no Mac e guarda os discos das VMs. O cluster só armazena os objetos `SiliconVM`. Se um objeto é apagado com o daemon desligado, ele percebe na próxima partida e remove o estado que sobrou. É o comportamento normal de um controller, e é o que você quer.

Agora recrie seu cluster kind, ou inicie o daemon com o contexto errado. O API server responde, os CRDs estão lá e a lista de VMs vem vazia. Para o daemon, todas as VMs do Mac parecem apagadas. A v0.5.1 removia todas, com os discos.

Uma resposta vazia do cluster errado é idêntica a um pedido de limpeza.

A v0.6.0 registra a qual cluster o estado pertence, usando o UID do namespace `kube-system`. Ele nasce com o cluster e muda quando o cluster é recriado. Se não bater, o daemon para, não mexe em nada e diz o que fazer:

```
~/.kubesilicon holds VMs or jobs of another cluster: start with another -root, or, to DELETE
their disks and results and use it for this cluster, run: echo <uid> > ~/.kubesilicon/cluster
```

Minha primeira versão só conferia na partida. Uma segunda revisão trocou o cluster com o daemon rodando, e o disco sumiu de novo. Por isso o daemon agora também pergunta antes de remover o estado de qualquer objeto que não encontre.

## O que mais mudou

| Situação | v0.5.1 | v0.6.0 |
|---|---|---|
| Cluster recriado ou contexto errado | discos das VMs apagados | o daemon para, os discos ficam |
| CRDs não instalados | espera para sempre, em silêncio | encerra e avisa |
| `sha256` errado em uma imagem | baixa de novo sem parar | tenta a cada 30 s |
| VM não inicia | motivo só em um arquivo no Mac | motivo em `status.message` |
| VM sem `Ready` | o nome DNS ainda resolve | só resolve com `Ready` |
| Já existe um Service com o nome da VM | a VM recebe parte do tráfego dele | fica intocado |
| Job termina com processos em segundo plano | continuam rodando | terminam com ele |

## A parte fora do sandbox

O script de um `SiliconJob` roda com `sandbox-exec`. O processo que baixa as entradas e envia as saídas, não. Se um job declarasse `model.pt` como saída e deixasse um symlink no lugar, esse processo seguia o link e enviava o arquivo apontado, de qualquer lugar que meu usuário consiga ler.

O diretório de trabalho agora é aberto uma vez, antes de o script rodar, com o `os.Root` do Go. Todo caminho é resolvido dentro dele, então um link que aponta para fora é recusado.

O outro estava no cache de imagens. O `spec.disk.sha256` fixa uma imagem, mas o arquivo de cache tinha como nome a URL e o checksum colados. Uma URL terminada no checksum caía no mesmo arquivo da imagem fixada, e o que já estava em cache não era conferido de novo. Uma quebra de linha na chave resolveu.

## Instalar sem Go

As releases agora trazem binários assinados e os CRDs:

```sh
V=v0.6.0
URL=https://github.com/Matheus-Thurler/KubeSilicon/releases/download/$V
mkdir -p ~/.local/bin && curl -fsSL $URL/kubesilicon-$V-darwin-arm64.tar.gz | tar -xz -C ~/.local/bin kubesilicond kubesilicon
kubectl --context kind-<your-cluster> apply -f $URL/crds.yaml
~/.local/bin/kubesilicond -context kind-<your-cluster>
```

A assinatura é ad hoc, sem notarização, então o macOS bloqueia uma cópia baixada pelo navegador. Com `curl` funciona.

## Limites

- **Continua sendo um Mac.** Sem failover, sem live migration, sem GPU para as VMs.
- **O sandbox não é uma fronteira contra código hostil.** Só deixe criar jobs quem você deixaria entrar nesse Mac.
- **Um processo que se solta com `setsid` sobrevive ao job** e pode mexer nos arquivos do próximo job com o mesmo nome. Está em uma [issue aberta](https://github.com/Matheus-Thurler/KubeSilicon/issues/46).
- **O mínimo é macOS 13, no papel.** Só rodei no macOS 27.

## Atualizando

Aplique os CRDs e a role de novo antes de reiniciar o daemon. A nova checagem precisa ler o namespace `kube-system`, e com a role antiga o daemon para e avisa.

```sh
kubectl apply -f config/crd/ -f config/rbac/daemon.yaml
make install CTX=kind-<your-cluster>
```

Se o estado no seu Mac é de um cluster que não existe mais, o daemon recusa na primeira partida. A ideia é essa: você decide o que fazer com esses discos antes dele. Cada imagem de VM também é baixada mais uma vez.

A lista completa está nas [notas da release](https://github.com/Matheus-Thurler/KubeSilicon/releases/tag/v0.6.0).
