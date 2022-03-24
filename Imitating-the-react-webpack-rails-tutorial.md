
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
<summary>To install on OpenBSD/adJ</summary>

```sh
sudo apt install redis-server
```

</details>
