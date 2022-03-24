
# Stack

* `sudo apt install ruby` will install 2.7.4 (I changed the Gemfile to allow it)
* `sudo apt install redis-server` will install 6.0.15
* `sudo apt install nodejs` would install 12.22.5 that will not work so
  ** Install nvm with `
  ** With nvm install a version that worked for us `nvm install 16.14.0`

# Preparing

I prefer to install gems in `/var/bundle` so I created the directory and gave permission to my user and run `bundle install --path /var/bundle`

There are compilation problems with libv8 (it is frequent):

![image](https://user-images.githubusercontent.com/701221/159925742-059c3185-7079-434c-a46c-d5511e889791.png)

Solved by running
```
sudo gem install --install-dir /var/bundle/ruby/2.7.0/ mini_racer
```


