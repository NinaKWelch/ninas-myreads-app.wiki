## Set Up

You must have a Heroku account set up and be signed in before taking these actions.

1. Go to the project root folder and run `heroku create my-reads-app --buildpack mars/create-react-app`

2. Add a _static.json_ fie to the root folder

```
{
    "root": "build/",
    "routes": {
      "/**": "index.html"
    },
    "https_only": true
}
```

3. Commit changes to git and heroku

```
git add .
git commit -m 'add heroku'
git push heroku master

// or to a branch
git push heroku $BRANCH_NAME:master
```

4. Run `heroku open` to view the app online

## Links

- [Heroku Buildpack for create-react-app](https://github.com/mars/create-react-app-buildpack)
- [Heroku Buildpacks](https://devcenter.heroku.com/articles/buildpacks)