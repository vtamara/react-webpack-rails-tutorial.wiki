
# 1. Classic 

doas gem install rails
rails new imitate_rwrt --skip-javascript --skip-hotwire --skip-asset-pipeline --skip-action-text --skip-action-mailbox --skip-action-mailer --database=postgresql
cd imitate_rwrt

bin/rails g scaffold comment author:text 

<details>
<summary>To install on MacOS</summary>

```sh
brew install redis
```

</details>
<details>
<summary>To install on OpenBSD/adJ</summary>

```sh
doas pkg_add redis
```

</details>
<details>
<summary>To install on Ubuntu</summary>
<p>
Once nvm is installed, and using a version, let's say 16.14.0:

```sh
sudo ~/.nvm/versions/node/v16.14.0/bin/npm install --global yarn
```

</p>
</details>
