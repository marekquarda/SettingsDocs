# Create new repository on remote Fedora server

cd repositories/
git init --bare izgopegl2026.git

Open repo to change
```
//$ git remote set-url origin ssh://admin@NasStation:/volume1/git-server/new-git-repo
//$ git remote set-url origin ssh://git@fedora:/home/git/repositories/directx11.git
//git remote set-url origin ssh://git@fedora:/home/git/repositories/repositories/izgopegl2026.git
git remote add origin ssh://git@fedora:/repositories/izgopegl2026.git
git fetch
git push
git push --set-upstream master master
$ git config --global user.email "mquarda@centrum.cz"
$ git config --global user.name "Marek Xara Quarda"
```

Test clone 
```
git clone ssh://git@fedora:/home/git/repositories/repositories/izgopegl2026.git
```
Info remote repo
```
git remote -v
```
