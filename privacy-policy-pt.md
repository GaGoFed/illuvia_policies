# Illuvia — Política de privacidade

**Última atualização: 13 de agosto de 2026 · Aplica-se ao Illuvia 1.0.0 para Windows**

## Em resumo

O Illuvia não recolhe nada. Não tem servidores, nem contas, nem ferramentas de
análise, e não abre qualquer ligação de rede por iniciativa própria. Tudo o que
escreve fica em ficheiros no seu PC, sob a sua conta do Windows.

## O que o Illuvia guarda, e onde

Tudo o que introduz — tarefas, listas, transações, contas, os ativos que
acompanha e quanto pagou por eles, planos de pagamento, desejos, veículos,
definições — é escrito em ficheiros dentro da sua pasta de utilizador:

```
%APPDATA%\Gagofed\Illuvia\database\
```

É essa a pasta, quer o Illuvia venha da Microsoft Store quer seja executado a
partir de uma compilação normal: os dados não vivem dentro do pacote instalado.

Esses ficheiros estão **encriptados em disco** com AES-256. A chave é gerada no
seu PC no primeiro arranque e guardada no Gestor de Credenciais do Windows,
protegida para a sua conta do Windows (DPAPI). Nunca deriva do seu PIN ou
palavra-passe, e nunca sai da máquina. Quem copiasse os ficheiros para outro PC,
ou tentasse lê-los a partir de outra conta do Windows, não conseguiria
desencriptá-los.

O Illuvia escreve também um registo de diagnóstico em texto simples:

```
%APPDATA%\Gagofed\Illuvia\logs\illuvia.log
```

Regista o que a aplicação fez — que módulo carregou, quantos registos leu, o que
dizia um erro — para que um problema possa ser compreendido mais tarde. Está
limitado a 5 MB com até três ficheiros rodados, não é enviado para lado nenhum e
pode apagá-lo quando quiser. Não está encriptado: se o enviar para pedir apoio,
leia-o primeiro.

## O que o Illuvia não faz

- **Nenhuma recolha de dados.** Sem estatísticas de utilização, sem relatórios
  de falhas, sem análise, sem publicidade, sem definição de perfis, sem
  identificadores de qualquer tipo.
- **Nenhuma conta.** Não há nada para registar, e não é preciso um endereço de
  e-mail para usar a aplicação.
- **Nenhuma rede.** O pacote da aplicação não declara qualquer capacidade de
  ligação à Internet e a aplicação não faz pedidos. Funciona com o cabo de rede
  desligado.
- **Nenhum terceiro.** Nada do que introduz é partilhado com quem quer que seja,
  porque não há ninguém com quem partilhar.

## Quando algo sai da aplicação

**Abrir uma ligação.** Se guardar a ligação de uma loja num desejo, ou usar a
ligação de donativo, ao tocar nela o endereço passa para o seu navegador
predefinido. A partir daí está nesse site, sob a política de privacidade dele,
não sob esta. O Illuvia não descarrega a página.

**Fazer uma cópia de segurança.** Uma cópia é um único ficheiro com tudo lá
dentro, guardado onde escolher. Como sai do computador é consigo:

- **Exportar sem palavra-passe** (predefinição). O ficheiro é escrito como JSON legível. É
  a única forma de inspecionar uma cópia ou de a abrir com algo que não seja o
  Illuvia, e é tão privado quanto o sítio onde o puser. Contém tudo o que
  introduziu exceto — a menos que tenha decidido de outra forma — as
  palavras-passe guardadas num plano de pagamento (ver abaixo).
- **Exportar com palavra-passe.** O ficheiro é selado com AES-256, com uma chave
  derivada da sua palavra-passe (Argon2id). Pode ser restaurado em qualquer
  máquina, e sem essa palavra-passe não abre: ninguém a pode recuperar por si.

As cópias que o Illuvia escreve para si próprio — as automáticas, e a cópia de
segurança feita antes de um restauro ou de uma importação — estão sempre seladas
com a chave deste PC. Ficam na pasta do Illuvia, e desinstalar a aplicação
deixa-as lá com tudo o resto.

**Levar um ficheiro a uma IA.** Definições → Assistente de IA guarda um documento
que descreve o formato que o Illuvia importa, para que possa pedir à IA que
preferir que transforme as suas notas ou uma folha de cálculo num ficheiro que a
aplicação saiba ler. Dentro do Illuvia não há nenhuma IA e a aplicação não fala
com nenhum serviço desse tipo: o que colar nessa conversa, e o que esse serviço
depois fizer com isso, é consigo e com eles. O Illuvia só lê o ficheiro que
trouxer de volta.

## As palavras-passe que guarda para outros serviços

Um plano de pagamento pode conter o nome de utilizador e a palavra-passe do
serviço que paga — a sua conta da luz, uma subscrição — porque é aí que os
procura. São guardados como qualquer outro campo: na base de dados, cifrados em
repouso, só neste PC. Nunca são enviados para lado nenhum, e o Illuvia não tem
forma de os usar.

**As cópias de segurança deixam-nas de fora, e é assim que a aplicação chega.**
Definições → Cópia de segurança → *Ocultar palavras-passe* está ligado até que o
desligue, e enquanto estiver ligado cada cópia que o Illuvia escreve — as que
exporta, seladas ou não, e as automáticas — leva o nome de utilizador mas não a
palavra-passe. Vale a pena sabê-lo antes de precisar e não depois: **uma cópia
ocultada não consegue devolver essas palavras-passe.** Ao restaurá-la esses
campos ficam vazios, e a janela de restauro di-lo antes de substituir seja o que
for.

Desligue o interruptor e as palavras-passe viajam dentro do ficheiro como
qualquer outro campo — é isso que permite que um restauro reponha os seus dados
tal como estavam, e é também por isso que uma **exportação sem palavra-passe**
passa então a contê-las em claro. O Illuvia avisa antes de escrever uma.

As duas cópias de segurança que o Illuvia faz para si próprio — antes de um
restauro e antes de uma importação — nunca são ocultadas, diga o que disser o
interruptor. Existem para anular essas operações, e uma cópia que deixasse de
fora as palavras-passe transformaria uma anulação numa perda definitiva.

## O bloqueio da aplicação

O PIN ou a palavra-passe que abrem o Illuvia são outra coisa, e nunca são
guardados. O que é guardado é
um hash Argon2id, com um sal aleatório, no Gestor de Credenciais do Windows,
junto à chave de encriptação. O Windows Hello, se o ativar, é gerido
inteiramente pelo Windows: o Illuvia recebe apenas um sim ou um não e nunca vê
dados biométricos.

## Apagar os seus dados

Definições → Segurança → *Esvaziar todos os módulos* elimina tudo o que introduziu.
Ao lado, *Apagar todos os dados* remove também a chave de encriptação e a credencial: é o
que faz o percurso «esqueci-me do PIN».

**Desinstalar o Illuvia não apaga os seus dados.** O Windows remove a aplicação e
deixa as pastas indicadas acima onde estão, de modo que ao reinstalar encontra
tudo como deixou. Se quiser que os dados desapareçam também, use primeiro um dos
dois comandos, ou apague a pasta `%APPDATA%\Gagofed\Illuvia\`: lá dentro estão a base de
dados, o registo e as cópias automáticas.

As cópias de segurança que exportou não são tocadas por nenhuma destas
operações: só o utilizador sabe onde estão.

## Menores

O Illuvia é um organizador pessoal de uso geral. Não se dirige a crianças e não
recolhe informação de ninguém, de nenhuma idade.

## Alterações a esta política

Se uma versão futura do Illuvia vier a mudar o que faz com os seus dados, esta
página será atualizada antes de essa versão ser publicada, e a alteração será
descrita nas notas de lançamento.

## Contacto

Questões sobre esta política: **illuvia.dev@gmail.com**
