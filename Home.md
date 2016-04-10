Welcome to the anqi-python wiki!
haha, i've never seen this wonderful tool before. Hope it will help a lot in the future.

关于在本地提交代码总是需要输入用户名和密码的问题的解决：
https://help.github.com/articles/generating-an-ssh-key/
参照这个guide来，就是需要在git bash中生成一个ssh key, 然后先把私钥添加到本地的ssh agent中，再把公钥添加到github账户的ssh key仓库中。最后测试连接。
