Welcome to the Yasav wiki!

## Used in this project
Here are listed some projects and techs we use in Yasav app.

- [react-native-i18n](https://github.com/AlexanderZaytsev/react-native-i18n)
- [ex-react-native-i18n](https://github.com/xcarpentier/ex-react-native-i18n) : Same component as before, except it works on Expo (see [this issue](https://github.com/AlexanderZaytsev/react-native-i18n/issues/77) for details).

## Common Errors & Tips

- On Linux, if Expo returns an error like ```Error: ENOSPC```, just try to run : 
```bash
$ echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p 
```
More details on this error [here](https://stackoverflow.com/questions/22475849/node-js-error-enospc/32600959)

- Do not use NativeBase's List element, it will be deprecated as said [here](https://github.com/GeekyAnts/NativeBase/issues/1493). Use React Native [FlatList](https://facebook.github.io/react-native/docs/flatlist.html) instead, that has the same behaviour.

## Git Vizualisation of the tree

git log --graph --oneline --all
 
## Form validation

We thought about using Validate.js for form validation (seems to be powerful and ok to use). 
We decided not to use it, because we don't need many functions on form validation (just "not empty" basically)

## Import
In the package.json of a folder, you can define its name for including. Cf: src/package.json