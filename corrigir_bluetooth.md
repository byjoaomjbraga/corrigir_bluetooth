# Como corrigir problemas de áudio Bluetooth no Pop!_OS 22.04

Este guia reúne algumas tentativas para resolver falhas de conexão com fones e caixas de som Bluetooth. Faça as etapas na ordem e teste a conexão depois de cada alteração: assim, fica mais fácil identificar o que resolveu o problema.

> **Atenção:** algumas etapas alteram a configuração do Bluetooth e podem afetar outros dispositivos. A opção `bredr`, por exemplo, prioriza o Bluetooth clássico e pode impedir o uso de dispositivos que dependem de Bluetooth Low Energy (BLE). Se você usa teclado, mouse ou outro acessório BLE, pule essa etapa caso não seja necessária.

## 1. Reinstalar os componentes de Bluetooth e áudio

O PipeWire é usado para áudio no Pop!_OS 22.04. Reinstalar o suporte Bluetooth de áudio e instalar o Blueman pode ajudar quando o perfil de áudio não está disponível.

No Terminal, execute:

```bash
sudo apt update
sudo apt install --reinstall libspa-0.2-bluetooth pipewire-audio-client-libraries blueman bluez-tools
```

Digite sua senha quando solicitado. Ao digitar no Terminal, os caracteres da senha não aparecem; isso é normal.

## 2. (Opcional) Priorizar Bluetooth clássico para áudio

Use esta configuração apenas se o dispositivo de áudio não conectar e você suspeitar de um conflito com Bluetooth Low Energy.

1. Abra o arquivo de configuração:

   ```bash
   sudo nano /etc/bluetooth/main.conf
   ```

2. Procure a seção `[General]`. Nela, adicione ou ajuste as linhas abaixo, sem `#` no início. Se a seção já existir, não crie uma segunda:

   ```ini
   [General]
   ControllerMode = bredr
   FastConnectable = true
   ```

3. Salve com `Ctrl + O`, confirme com `Enter` e saia com `Ctrl + X`.

Essa configuração prioriza o Bluetooth clássico, usado por muitos dispositivos de áudio, mas pode afetar acessórios BLE.

## 3. (Opcional) Desativar a suspensão automática do adaptador

Se o adaptador Bluetooth estiver entrando em suspensão e perdendo a conexão, crie uma regra para desativar a suspensão automática do módulo `btusb`:

```bash
echo "options btusb enable_autosuspend=n" | sudo tee /etc/modprobe.d/btusb.conf
```

A alteração normalmente passa a valer após reiniciar o computador.

## 4. Remover o pareamento antigo do dispositivo

Um pareamento salvo pode estar desatualizado. Antes de apagar dados do sistema, remova **somente o dispositivo com problema** pelo Blueman:

1. Abra o **Gerenciador de Bluetooth (Blueman)**.
2. Encontre o fone ou a caixa de som na lista.
3. Clique com o botão direito e escolha a opção para remover ou esquecer o dispositivo.

> **Atenção:** o procedimento abaixo apaga os pareamentos salvos de **todos** os dispositivos Bluetooth do computador. Use-o somente se remover e parear novamente o dispositivo pelo Blueman não resolver. Você precisará parear seus dispositivos outra vez.

Para limpar o banco de pareamentos:

```bash
sudo systemctl stop bluetooth
sudo rm -rf /var/lib/bluetooth/*
```

Depois, reinicie o computador. O serviço Bluetooth voltará a iniciar e você poderá parear os dispositivos novamente.

## 5. Reiniciar e conectar novamente

Reinicie o computador para aplicar as alterações feitas nas etapas anteriores. Depois:

1. Coloque o fone ou a caixa de som em modo de pareamento.
2. Abra o Blueman e clique em **Pesquisar**.
3. Quando o dispositivo aparecer, clique nele com o botão direito e escolha **Parear**.
4. Depois de parear, escolha **Conectar**. Se for solicitado um perfil, selecione **Audio Sink**.

## Se o problema continuar

Abra o Terminal e execute `bluetoothctl`. Tente conectar o dispositivo e anote a mensagem de erro exata por exemplo, `br-connection-profile-unavailable` ou `Protocol not available`. Com essa mensagem, é possível investigar a causa com mais precisão.
