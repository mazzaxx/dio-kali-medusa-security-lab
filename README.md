# Auditoria de Segurança com Kali Linux, Medusa e Metasploitable 2

Projeto desenvolvido durante o desafio da DIO para demonstrar técnicas de reconhecimento e auditoria de autenticação em um ambiente de laboratório utilizando Kali Linux, Metasploitable 2 e Medusa.

---

# Objetivo

O objetivo deste laboratório foi compreender o funcionamento da fase de reconhecimento de rede, identificação de serviços expostos e avaliação de mecanismos de autenticação em um ambiente vulnerável controlado.

---

# Ambiente utilizado

| Máquina | Função |
|----------|---------|
| Kali Linux | Máquina de Auditoria |
| Metasploitable 2 | Máquina Vulnerável |

Virtualização

- Oracle VirtualBox

Rede

Host Only

Faixa

```
192.168.56.0/24
```

---

# Descoberta do Host

Após configurar a rede Host-Only foi possível localizar a máquina vulnerável.

IP identificado

```
192.168.56.101
```

---

# Enumeração de Serviços

Foi realizada a enumeração dos serviços utilizando o Nmap.

Serviços identificados

- FTP
- SSH
- HTTP
- NetBIOS
- SMB

Imagem

![](images/nmap-enumeracao-servicos.png)

---

# Auditoria de Autenticação

Foi realizada uma auditoria de autenticação em ambiente de laboratório utilizando a ferramenta Medusa.

Durante o experimento foi possível validar combinações de credenciais previamente configuradas no ambiente vulnerável.

Imagem

![](images/medusa-auditoria-http.png)

---

# Wordlists

Usuários

```
admin
administrator
guest
user
root
msfadmin
```

Senhas

```
123456
password
admin
admin123
qwerty
msfadmin
```

---

# Vulnerabilidades observadas

- Utilização de credenciais fracas
- Serviços desnecessários expostos
- Diversos protocolos antigos habilitados
- Ausência de autenticação multifator

---

# Medidas de mitigação

- MFA
- Rate Limiting
- Senhas fortes
- Bloqueio após tentativas consecutivas
- Monitoramento de logs
- IDS/IPS
- Atualizações de segurança
- Desativação de serviços não utilizados

---

# Ferramentas utilizadas

- Kali Linux
- VirtualBox
- Nmap
- Medusa
- Metasploitable 2

---

# Considerações

Todo o laboratório foi realizado exclusivamente em ambiente controlado para fins educacionais.

Nenhum sistema de terceiros foi utilizado.