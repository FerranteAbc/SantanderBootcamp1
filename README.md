# SantanderBootcamp1

# 🛡️ Projeto de Cibersegurança: Simulador de Malware (Educacional)

Este projeto foi desenvolvido como parte de um desafio de código com o objetivo de **compreender o funcionamento interno** de malwares comuns, como Ransomware e Keyloggers, em um ambiente controlado e seguro.

**⚠️ AVISO LEGAL IMPORTANTE**
Todo o conteúdo deste reposit-ório é estritamente para **fins educacionais**. A replicação ou uso desses scripts para atividades maliciosas é ilegal e antiética. O autor não se responsabiliza pelo mau uso das informações aqui contidas.

---

## 1. Simulação de Ransomware

O ransomware é um tipo de malware que sequestra os dados da vítima, geralmente criptografando-os, e exige um pagamento (resgate) para liberar o acesso a eles.

### 1.1. Conceito da Simulação

O script simula esse comportamento em três etapas:
1.  **Geração de Chave:** Utiliza a biblioteca `cryptography` (baseada no algoritmo Fernet) para gerar uma chave de criptografia simétrica.
2.  **Criptografia:** O script localiza arquivos de teste (ex: `.txt`) em um diretório específico e usa a chave para criptografá-los, tornando-os ilegíveis.
3.  **Mensagem de Resgate:** Cria um arquivo `LEIA_ME.txt` no mesmo diretório, explicando (de forma simulada) o que aconteceu e como "recuperar" os arquivos.

### 1.2. Exemplo de Conceito (Snippet)

Para entender o núcleo da criptografia com Fernet, o processo envolve:

```python
from cryptography.fernet import Fernet

# 1. Gerar uma chave (em um cenário real, o invasor guardaria isso)
key = Fernet.generate_key()
cipher_suite = Fernet(key)

# 2. Criptografar dados (ex: o conteúdo de um arquivo)
dados_originais = b"Este eh um arquivo de teste secreto."
dados_criptografados = cipher_suite.encrypt(dados_originais)

print(f"Dados Criptografados: {dados_criptografados}")

# 3. Descriptografar dados (o que a vítima faria se pagasse)
dados_descriptografados = cipher_suite.decrypt(dados_criptografados)
print(f"Dados Originais: {dados_descriptografados}")
```

### 1.3. Como Funciona a Descriptografia

O script de "descriptografia" faria o processo inverso: solicitaria a chave (que só o invasor teria) e, ao recebê-la, usaria `cipher_suite.decrypt()` para reverter os arquivos ao seu estado original.

---

## 2. Simulação de Keylogger

Keyloggers são malwares que monitoram e registram secretamente cada tecla que um usuário pressiona em seu teclado. Os dados capturados são então salvos e, muitas vezes, enviados para o invasor.

### 2.1. Conceito da Simulação

O script utiliza a biblioteca `pynput` para "ouvir" os eventos do teclado.

1.  **Captura:** Um "listener" (ouvinte) de teclado é iniciado em segundo plano.
2.  **Registro:** Cada tecla pressionada é capturada. Para esta simulação, ela é registrada em um arquivo local (ex: `key_log.txt`).
3.  **Envio (Conceito):** Em um ataque real, o script tentaria enviar esse arquivo `key_log.txt` para um servidor ou e-mail controlado pelo invasor em intervalos regulares, usando bibliotecas como `smtplib` (para e-mail).

### 1.2. Exemplo de Conceito (Snippet)

O núcleo de um keylogger é o "ouvinte" de eventos. A biblioteca `pynput` torna isso simples:

```python
from pynput.keyboard import Listener

# Funcao chamada toda vez que uma tecla eh pressionada
def ao_pressionar(tecla):
    try:
        # Tenta registrar a tecla como um caractere normal
        print(f"Tecla pressionada: {tecla.char}")
        
        # Em um script real, 'print' seria substituido por:
        # with open("key_log.txt", "a") as log:
        #     log.write(tecla.char)
            
    except AttributeError:
        # Lida com teclas especiais (ex: Shift, Ctrl, Espaco)
        print(f"Tecla especial pressionada: {tecla}")

# Inicia o ouvinte
print("Iniciando monitoramento... (Pressione 'Esc' para parar)")
with Listener(on_press=ao_pressionar) as ouvinte:
    ouvinte.join()
```

---

## 3. 🛡️ Reflexão sobre Defesa e Mitigação

A parte mais importante deste estudo é entender como **prevenir** e **detectar** essas ameaças.

### 3.1. Defesa contra Ransomware

* **Backups (A Regra 3-2-1):** A defesa mais eficaz. Mantenha **três** cópias dos seus dados, em **duas** mídias diferentes, com **uma** cópia mantida **offline** (fora do alcance da rede). Se você for infectado, pode simplesmente restaurar seus dados do backup offline.
* **Monitoramento de Comportamento:** Ferramentas de *Endpoint Detection and Response* (EDR) e antivírus modernos não dependem apenas de assinaturas. Eles monitoram comportamentos suspeitos, como um processo que começa a ler e criptografar rapidamente um grande número de arquivos.
* **Princípio do Menor Privilégio:** Não use uma conta de administrador para tarefas diárias. Se o malware for executado, ele terá apenas as permissões limitadas da sua conta de usuário.
* **Conscientização:** A maioria dos ransomwares entra por e-mials de *phishing*. Treinar usuários para não clicar em links ou anexos suspeitos é fundamental.

### 3.2. Defesa contra Keyloggers

* **Antivírus e Anti-Malware:** Soluções de segurança de boa reputação são projetadas para detectar keyloggers conhecidos e bloquear processos que tentam "enganar" o sistema operacional para monitorar o teclado.
* **Firewall de Saída:** Um keylogger precisa enviar os dados. Um firewall bem configurado (seja de software ou de rede) pode bloquear conexões de saída não autorizadas, impedindo que o log de teclas chegue ao invasor.
* **Sandboxing:** Executar aplicativos suspeitos (como um anexo de e-mail) em um ambiente isolado (*sandbox*) impede que ele tenha acesso ao hardware real do sistema, como o teclado.
* **Teclados Virtuais:** Para inserir informações muito sensíveis (como senhas de banco), muitos sites oferecem um teclado virtual na tela. Como você clica com o mouse, o keylogger não registra as teclas.
* **Autenticação de Múltiplos Fatores (MFA):** Mesmo que um invasor roube sua senha com um keylogger, ele ainda não conseguirá fazer login sem o segundo fator (como um código do seu celular).
