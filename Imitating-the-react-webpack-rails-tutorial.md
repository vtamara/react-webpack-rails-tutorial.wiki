
# 1. Classic 

doas gem install rails
rails new imitate_rwrt --skip-javascript --skip-hotwire --skip-asset-pipeline --skip-action-text --skip-action-mailbox --skip-action-mailer --database=postgresql
cd imitate_rwrt

bin/rails g scaffold comment author:text 

<details>
<summary>To install on MacOS</summary>
<p>
```sh
brew install redis
```
</p>
</details>
<details>
<summary>To install on OpenBSD/adJ</summary>
<p>
```sh
doas pkg_add redis
```
</p>

</details>