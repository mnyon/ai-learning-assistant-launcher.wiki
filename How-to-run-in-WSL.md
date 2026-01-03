原本的`package.json`中`start`值为`chcp 65001 && cross-env NODE_ENV=development electron-forge start`。

``` json
"scripts": {
    "start": "chcp 65001 && cross-env NODE_ENV=development electron-forge start",
    "package": "cross-env NODE_ENV=production electron-forge package",
    "make": "cross-env NODE_ENV=production electron-forge make --target @electron-forge/maker-zip",
    "make-mini": "cross-env NODE_ENV=production MAKE_MINI=true electron-forge make --target @electron-forge/maker-zip",
    "publish": "cross-env NODE_ENV=production electron-forge publish",
    "lint": "eslint --ext .ts,.tsx .",
    "lint:fix": "eslint --fix --ext .ts,.tsx ."
},
```

修改为`cross-env NODE_ENV=development electron-forge start`。然后`npm run start`就可以顺利启动。