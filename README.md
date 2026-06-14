# gitfuckit
command i use to be a good dev


#### Custom command: gitfuckit
```

gitfuckit() {
  echo "→ gitfuckit: staging all changes (git add .)"
  git add . || { echo "git add failed"; return 1; }

  echo '→ gitfuckit: committing with message "nova used gitfuckit, pushed all without consideration"'
  git commit -m "nova used gitfuckit, pushed all without consideration" || { echo "commit failed (nothing to commit?)"; return 1; }

  echo "→ gitfuckit: pushing..."
  git push
}
```
