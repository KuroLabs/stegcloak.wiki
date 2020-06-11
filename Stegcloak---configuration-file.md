# --config

Stegcloak has an interactive **CLI** which prompts for password and masks it given they're sensitive and we didn't want users to expose it out. To avoid prompts and use Stegcloak in other programs - a **JSON** config file can be passed with the necessary inputs and stdout.

### Hide

```js
{
 "secret": "Attack at Dawn!",
 "cover": "We need food supplies here",
 "password": "Heil Hitler",
 "output": "out.txt" //optional default -> clipboard
 "integrity":false, //optional default -> false
 "nocrypt":false //optional default -> false
}
```

### Reveal
```js
{
"message": "We need food supplies here", // Stegcloaked message
"password": "Heil Hitler",
"output": "out.txt" //optional
}
```

The key "password" can be made optional in your configs by setting it in an environment variable **STEGCLOAK_PASSWORD**

If no "output" key is given, Stegcloak **CLI** applies its default action of copying the result to the clipboard if it's a ```hide``` operation else prints the deciphered secret in **STDOUT** if it's a ```reveal``` operation.

