<div align="center">

# Água da Letícia

**Aplicativo Android para organizar lembretes de hidratação ao longo do dia.**

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)

<img src="./portfolio-icon.svg" alt="Ícone do aplicativo Água da Letícia" width="140">

</div>

## Sobre o projeto

O **Água da Letícia** é um aplicativo Android criado para lembrar o usuário de beber água em horários definidos. A proposta é simples: deixar os lembretes organizados e permitir que sejam ativados ou desativados diretamente no aplicativo.

A aplicação utiliza recursos nativos do Android para agendar os avisos e exibir notificações mesmo quando o aplicativo não está aberto.

## O que o aplicativo faz

- **Ativar lembretes:** agenda os avisos diários quando o usuário seleciona a opção de ativar.
- **Desativar lembretes:** cancela os alarmes agendados.
- **Seis horários por dia:** os avisos são programados para 10h30, 12h30, 14h30, 16h30, 18h30 e 20h30.
- **Notificações do Android:** utiliza um canal próprio de notificações, com importância alta e vibração habilitada.
- **Permissões:** solicita a permissão de notificações nas versões recentes do Android e verifica a permissão para agendar alarmes exatos.
- **Retomada após reinicialização:** o aplicativo possui um receptor para reorganizar os lembretes após o aparelho reiniciar ou o pacote ser atualizado.

## Como os lembretes funcionam

1. O usuário abre o aplicativo.
2. Ao ativar os lembretes, a aplicação verifica as permissões necessárias.
3. O agendador calcula o próximo horário de cada aviso.
4. O Android dispara o alarme no horário programado.
5. Um receptor recebe o evento e apresenta a notificação.
6. O usuário pode desativar os avisos pelo próprio aplicativo, cancelando os alarmes.

## Tecnologias e recursos utilizados

- **Java:** linguagem usada na lógica do aplicativo.
- **Android SDK:** acesso às funcionalidades nativas do sistema.
- **Activity:** construção das telas principais.
- **AlarmManager:** agendamento dos lembretes.
- **PendingIntent:** representação das ações que o Android deve executar no horário programado.
- **BroadcastReceiver:** recebimento dos eventos dos alarmes e da reinicialização do aparelho.
- **NotificationChannel:** configuração do canal de notificações.
- **Gradle Kotlin DSL:** configuração da compilação do projeto.

## Estrutura principal

- **MainActivity.java:** tela principal e ações para ativar ou desativar os lembretes.
- **ReminderScheduler.java:** cálculo e agendamento dos seis horários.
- **AlarmReceiver.java:** recebe os alarmes e exibe as notificações.
- **BootReceiver.java:** reorganiza os lembretes após eventos de inicialização ou atualização.
- **AlarmActivity.java:** tela associada ao alerta.
- **activity_main.xml:** layout da tela principal.
- **activity_alarm.xml:** layout relacionado ao alerta.
- **AndroidManifest.xml:** declara as permissões e os componentes Android utilizados.

## Como abrir e executar

### Requisitos

- Android Studio.
- JDK compatível com o projeto (Java 17).
- Um dispositivo Android ou emulador.

### Passo a passo

1. Clone o repositório.
2. Abra a pasta do projeto no Android Studio.
3. Aguarde a sincronização do Gradle.
4. Selecione um dispositivo ou emulador Android.
5. Execute o aplicativo pelo Android Studio.
6. Conceda as permissões solicitadas para receber notificações e, quando necessário, agendar alarmes exatos.

## Compatibilidade e observações

- O projeto está configurado com **minSdk 23**, **compileSdk 35** e Java 17.
- O funcionamento de alarmes exatos depende da versão do Android e das permissões autorizadas no aparelho.
- A entrega de notificações também depende das configurações do sistema, como permissões e restrições de bateria.

## Imagens

O repositório inclui o ícone utilizado pelo aplicativo. Ainda não há uma captura de tela real da aplicação em execução; prefiro adicionar essa imagem quando for possível registrar a interface em um emulador ou aparelho Android, em vez de usar uma imagem que não represente a tela real.

---

**Desenvolvido por Luiz Felippe Fuly Netto da Silva.**

Contato: [lfelippenetto@gmail.com](mailto:lfelippenetto@gmail.com) · [GitHub](https://github.com/LLLuizin)
