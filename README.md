# Água da Letícia

Aplicativo Android de lembretes de hidratação. A proposta é simples: transformar uma intenção fácil de esquecer em lembretes distribuídos ao longo do dia.

## O que o app faz

- Permite ativar e desativar os lembretes.
- Agenda notificações diárias às 10h30, 12h30, 14h30, 16h30, 18h30 e 20h30.
- Usa `AlarmManager` e `BroadcastReceiver` para disparar os avisos.
- Cria um canal de notificações e solicita as permissões necessárias nas versões recentes do Android.
- Reagenda os próximos avisos após cada notificação.

## Tecnologias

- Java
- Android SDK
- Android `Activity`, `AlarmManager`, `PendingIntent` e `BroadcastReceiver`

## Como abrir

1. Baixe ou clone este repositório.
2. Abra a pasta do projeto no Android Studio.
3. Aguarde a sincronização do Gradle.
4. Execute em um dispositivo ou emulador Android.

O agendamento de alarmes exatos depende das permissões e das regras da versão do Android instalada.

## Sobre o projeto

Este projeto explora recursos nativos do Android, principalmente agendamento em segundo plano e notificações. Foi desenvolvido para praticar a construção de uma aplicação pequena, com uma função bem definida e interação direta com o sistema.

---

Desenvolvido por [Luizin](https://github.com/LLLuizin).
