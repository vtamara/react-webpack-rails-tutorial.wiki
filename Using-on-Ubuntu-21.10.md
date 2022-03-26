
Version 7feaf74

# Stack

* `sudo apt install ruby` will install 2.7.4 (I changed the Gemfile to allow it)
* `sudo apt install redis-server` will install 6.0.15
* `sudo apt install nodejs` would install 12.22.5 that will not work so:
  * Install nvm with `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`
  * Install a version of node that works for us `nvm install 16.14.0`
* To install yarn: `sudo ~/.nvm/versions/node/v16.14.0/bin/npm install --global yarn`

# Preparing

I prefer to install gems in `/var/bundle` so I created the directory and gave permission to my user and run `bundle install --path /var/bundle`

There are compilation problems with libv8 (this is so common that I think for a demo is better just to use node and remove `mini_racer` from the `Gemfile`):

![image](https://user-images.githubusercontent.com/701221/159925742-059c3185-7079-434c-a46c-d5511e889791.png)

Solved by running
```
sudo gem install --install-dir /var/bundle/ruby/2.7.0/ mini_racer
```
Running `rake db:setup` produced:
![image](https://user-images.githubusercontent.com/701221/159928552-37cc6b86-e332-4b6f-85c0-6b35502ad6aa.png)

This would not happen with `bin/rails db:setup`


When running without net-smtp:

![image](https://user-images.githubusercontent.com/701221/160009098-c74ebac5-1e91-4a03-8d83-ae9c3ae1c150.png)

# Running with Procfile.dev

* `bundle exec foreman start -f Procfile.dev` produced:
![image](https://user-images.githubusercontent.com/701221/159929809-61755195-8ff9-4a72-b7cc-31cc56ca3804.png)
because redis was already running, commenting the line in Procfile.dev worked

Also in Ubuntu happens the problem with `bootstrap-loader`
![image](https://user-images.githubusercontent.com/701221/159930392-955aecad-77c1-4cfb-8bf9-51d79cfb0bf9.png)

Maybe using `npm` instead of yarn would solve this, however I don't wat so:
```
cd node_modules/bootstrap_loader
yarn
yarn build
```

In adJ and in Ubuntu preparing bootrap_loader runs regression test that present 7 errors:
![image](https://user-images.githubusercontent.com/701221/159930980-6a8b1696-3be1-4770-82bf-564d777315c4.png)


# Using
The Simple React demo has a different behaviour, it doesn't add a new comment but changes the most recent:

https://user-images.githubusercontent.com/701221/159935786-4815d38b-1fbf-428f-a744-3a715bf1c4e5.mp4


Present in terminal one of the errors that it presents in adJ:
![image](https://user-images.githubusercontent.com/701221/159938757-f07712fd-c1a9-43de-a203-733575bde0d3.png)


# Running with Procfile.dev-static


# Running tests

Doing the same correction that in adJ:
* Changing background with before
* Removing when of name of shared contexts
* Running `RAILS_ENV=test bin/rails webpack:compile` before `rake`

produces as final result:

```
Finished in 1.23 seconds (files took 3.13 seconds to load)
50 examples, 48 failures
```

The most common is:
```
      48.3) Failure/Error: `#{cmd}`
            
            Errno::ENOENT:
              No such file or directory - --product-version
```


# Problems with react-webpack-rails-tutorial

* After bundle install it presents:
![image](https://user-images.githubusercontent.com/701221/159927132-b0567e6d-6530-4081-a7e0-d422aaac8a5a.png)
