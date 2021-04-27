# Conectarse al Servidor

```bash
ssh [USER@]HOST
```

Para no tener que ingresar la contraseña cada vez, se puede utilizar las siguientes guías / respuestas:

- [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [How do I set up SSH so I don't have to type my password?](https://superuser.com/q/8077)
- [How to avoid being asked passphrase](https://unix.stackexchange.com/a/12201)\
  `alias ssh-setup='eval $(ssh-agent) &> /dev/null && ssh-add'`
- [Why git can't remember my passphrase under Windows](https://stackoverflow.com/a/58784438)

