Welcome to the Yasav wiki!

## Used in this project
Here are listed some projects and techs we use in Yasav app.

- [react-native-i18n](https://github.com/AlexanderZaytsev/react-native-i18n)

## Common Errors & Tips

On Linux, if Expo returns an error like ```Error: ENOSPC```, just try to run : 
```bash
$ echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p 
```
More details on this error [here](https://stackoverflow.com/questions/22475849/node-js-error-enospc/32600959)