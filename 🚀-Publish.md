Publish a new version is quite easy: 

1. Edit the variable `__version__` variable in `campbot.__init__.py` with the new version number
2. Commit the change directly on master
3. Create a [new release](https://github.com/c2corg/CampBot/releases/new) on github. **Use the version number as release name!**

That's all! 😎

## Under the hood

A [github action](https://github.com/c2corg/CampBot/blob/master/.github/workflows/continuous-delivery.yml) will be run on each release on github, check that release name is the same as the version number, and will build and push the package to PyPI.

