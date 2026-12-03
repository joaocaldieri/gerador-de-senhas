# Gerador de Senhas

**A versão 2 já está online: [Gerenciador de Senhas](https://github.com/joaocaldieri/gerenciador-de-senhas)**

Programa em Python que gera senhas aleatórias em uma janelinha simples, feita com PySimpleGUI.

## Como funciona

1. Digite o site e o e-mail ou usuário
2. Escolha a quantidade de caracteres, de 1 a 50
3. Clique em **Gerar Senha**

A senha aparece na tela e é salva no arquivo `senhas.txt`, junto com o site e o usuário.

## Como rodar

Com Python e PySimpleGUI instalados:

```
python passwordgen.py
```

O `senhas.txt` não tem proteção, então não use para senhas reais.
