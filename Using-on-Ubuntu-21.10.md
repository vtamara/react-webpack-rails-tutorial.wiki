
# Stack

* `sudo apt install ruby` will install 2.7.4 (I changed the Gemfile to allow it)
* `sudo apt install redis-server` will install 6.0.15
* `sudo apt install nodejs` would install 12.22.5 that will not work so:
  * Install nvm with `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`
  * Install a version of node that works for us `nvm install 16.14.0`

# Preparing

I prefer to install gems in `/var/bundle` so I created the directory and gave permission to my user and run `bundle install --path /var/bundle`

There are compilation problems with libv8 (this is so common that I think for a demo is better just to use node and remove `mini_racer` from the `Gemfile`):

![image](https://user-images.githubusercontent.com/701221/159925742-059c3185-7079-434c-a46c-d5511e889791.png)

Solved by running
```
sudo gem install --install-dir /var/bundle/ruby/2.7.0/ mini_racer
```


# Problems with react-webpack-rails-tutorial

* After bundle install it presents:
![image](https://user-images.githubusercontent.com/701221/159927132-b0567e6d-6530-4081-a7e0-d422aaac8a5a.png)
