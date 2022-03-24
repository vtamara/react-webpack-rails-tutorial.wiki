
# Using react-webpack-rails-tutorial on adJ (distribution of OpenBSD)

# Issues on adJ/OpenBSD and solutions


## Running bundle 

It didn't work on adJ/OpenBSD 7.0 because it has node 12 and it requires node > 16.

On 7.1:
* There is node 16.14.0
* There is ruby 3.1.1 so we changed the ruby line in the `Gemfile`.
* `puma` presents some issues described (with workaround) at <https://github.com/pasosdeJesus/adJ/wiki/Notas-adJ-7.1a1>
* `libv8` has compilation issues and hence `mini_racer` will not compile.  However by default rails will use node that is good enough for a demo, and for that reason we took 

## Running webpacker

![i18n-1](https://user-images.githubusercontent.com/701221/159902823-6b232c09-2dff-4245-9065-10ae21535755.png)


![image](https://user-images.githubusercontent.com/701221/159895285-527b6762-bac8-4415-909a-12f5315cf85c.png)

Required adding `net-smtp` to `Gemfile`


# Issues with `react-webpack-rails-tutorial`

* Documentation is not precise:
  * Procfile.hot, Procfile.static, Procfile.spec, Procfile.static.trace, Procfile.express don't exist
  * 