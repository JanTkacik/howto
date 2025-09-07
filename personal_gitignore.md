# Personal gitignore

See [Idea article](https://medium.com/@peter_graham/how-to-create-a-local-gitignore-1b19f083492b)

## How to

Format of gitignore is same as normal gitignore

```
touch /pathto/.local_gitignore
```

```
git config --local -e
```

```
[core]
    ... (existing configurations)
    excludesfile = /pathto/.local_gitignore
[remote "origin"]
    ... (existing configurations)
[branch "master"]
    ... (existing configurations)
```
