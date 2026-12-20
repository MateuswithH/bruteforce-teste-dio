# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto feito para o desafio de código da DIO, com o objetivo de simular
ataques de força bruta em um ambiente de laboratório controlado e aprender
na prática como esse tipo de ataque funciona.
Para um melhor entendimento do que foi feito, consulte o "comandos" dentro da pasta projeto.

> Testes realizados apenas em máquinas virtuais propositalmente
> vulneráveis (Metasploitable2 e DVWA), em rede isolada (host-only), sem
> acesso à internet. Essas técnicas não devem ser usadas contra sistemas de
> terceiros sem autorização.

## O que foi feito

- Configuração de duas VMs no VirtualBox (Kali Linux e Metasploitable2) em
  rede host-only.
- Reconhecimento de portas e serviços com o **Nmap**.
- Ataque de força bruta em **FTP** usando o **Medusa**, com wordlists simples
  de usuários e senhas.
- Automação de tentativas de login no formulário web do **DVWA**.
- **Password spraying** em **SMB**, testando poucas senhas contra vários
  usuários, após enumerar os usuários com o `enum4linux`.

Nos comandos, `<ip-do-alvo>` deve ser substituído pelo IP real da VM alvo,
descoberto com o comando `ip a`.

## Exemplo de comando usado (FTP)

```bash
medusa -h <ip-do-alvo> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```
