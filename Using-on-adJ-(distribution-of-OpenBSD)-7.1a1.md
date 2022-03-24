
Version 7feaf74

# Issues on adJ/OpenBSD and solutions

It didn't work on adJ/OpenBSD 7.0 because it has node 12 and it requires node > 16.

On adJ 7.1a1 installing redis with `doas pkg_add redis` will result in this stack:

* ruby 3.1.1
* redis 6.2.5
* node 16.14.0
* postgresql 14.2


## Running bundle 

I installed gems required at `/var/www/bundler`

* We changed the ruby version required in the `Gemfile`.
* On adJ 7.1a1 `puma` presents some issues described (with workaround) at <https://github.com/pasosdeJesus/adJ/wiki/Notas-adJ-7.1a1>
* `libv8` has compilation issues and hence `mini_racer` will not compile.  However by default rails will use node that is good enough for a demo, and for that reason in the Gemfile we wrapped mini_racer in a conditional 

## Running webpacker

![i18n-1](https://user-images.githubusercontent.com/701221/159902823-6b232c09-2dff-4245-9065-10ae21535755.png)

These lines are very weird:
```
05:05:16 wp-client.1 |                 /home/vtamara/comp/rails/tmp/react-webpack-rails-tutorial/client/app/libs/i18n/default.js doesn't exist
...
05:05:16 wp-client.1 |         /home/vtamara/comp/rails/tmp/react-webpack-rails-tutorial/client/app/libs/i18n/translations.js doesn't exist
```
Because those files do exist.

Something similiar happens with:
![i18n-1_000](https://user-images.githubusercontent.com/701221/159903648-829569ce-206b-468f-a48f-ad8f2b2ec390.png)

Because `/home/vtamara/comp/rails/tmp/react-webpack-rails-tutorial/node_modules/bootstrap-loader/lib/bootstrap.loader.js` do exists.

However even with these errors, webpacker could run.


## Running rails

![image](https://user-images.githubusercontent.com/701221/159895285-527b6762-bac8-4415-909a-12f5315cf85c.png)

Adding `net-smtp` to `Gemfile` solved this issue.

After that it produces

![image](https://user-images.githubusercontent.com/701221/159905138-a0e7d304-71f5-4041-bb41-68dc8c61dd03.png)

I found that bootstrap-loader was needing build with
```
cd node_modules/bootstrap-loader
yarn
yarn build
```

And finally I could see the demo running with the same behavior of www.reactrails.com

![image](https://user-images.githubusercontent.com/701221/159908199-1d8588c9-10f5-402f-bf69-60fdc11fe312.png)


However:
* I couldn't see watch mode working, I made a trivial change to `client/app/bundles/comments/actions/comentsActionCreators.js`  but it didn't start a packing process.
* All th tabs produce in terminal this error:
```
 [react_on_rails] Warning: ReactOnRails: Your registered render-function (ReactOnRails.register) for NavigationBarApp\nincorrectly returned a React Element (JSX). Instead, return a React Function Component by\nwrapping your JSX in a function. ReactOnRails v13 will throw error on this, as React Hooks do not\nwork if you return JSX. Update by wrapping the result JSX of NavigationBarApp in a fat arrow function.
```


# Issues with `react-webpack-rails-tutorial`

* Documentation is not precise, for example `Procfile.hot`, `Procfile.static`, `Procfile.spec`, `Procfile.static.trace`, `Procfile.express` are mentioned in docs but they don't exist in repository.
* Choosing "React Router Demo" and "React demo" besides produce in terminal:
```
 [react_on_rails] Error: [@formatjs/intl Error MISSING_DATA] Missing locale data for locale: \"en\" in Intl.NumberFormat. Using default lo
cale: \"en\" as fallback. See https://formatjs.io/docs/react-intl#runtime-requirements for more details \n                                                      
```
* Too many dependencies.  Running yarn shows that this simple demo requires more than 50000 npm packages:

  ![many](https://user-images.githubusercontent.com/701221/159913718-12b033ab-5883-4ba8-ae50-2b2e68b07c05.png)

  And when webpack runs it requires around long time packing (aroun 10s in adJ):

  ![longpack](https://user-images.githubusercontent.com/701221/159918028-cf7c5364-f1b8-4c44-8299-02f17a00d7cf.png)


