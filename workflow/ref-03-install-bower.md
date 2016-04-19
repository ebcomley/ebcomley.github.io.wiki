# Install Bower

**Bower**
```
npm install -g bower
```

## Integration to your local development

### Create a bower.json

```
bower init
```

Press enter until the process finishes.

Add the following dependency to your bower.js:

```
“dependencies”: {
  “styleguide”: “git@github.com:uniglam/styleguide.git#master”
}
```


Add a `.bowerrc` file to the root of your project. This will ensure that the bower resources will load in the root of your project and paths inside grunt files will work without you having to edit them.

Inside the .bowerrc file add:

```
{
  “directory”: “bower_components”
}
```


### Install dependencies:

```
bower update
```

*You can .gitignore the `bower_components` directory which has just been created.*
