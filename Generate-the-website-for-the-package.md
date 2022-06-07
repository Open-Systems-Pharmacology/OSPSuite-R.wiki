# Building website

The [website](https://www.open-systems-pharmacology.org/OSPSuite-R/) for the _ospsuite_ package is built manually using the [pkgdown](https://pkgdown.r-lib.org/) package.

When you wish to update the website, you need to run the following command in the package root directory:

```r
pkgdown::build_site()
```

This will update the `/docs` folder in the package directory. The package version displayed on the website will be the same one in the `DESCRIPTION` file.

# Updating only certain pages

If you have already built a website and need to only update certain pages, you can use specific functions from pkgdown. For example,

```r
# to build changelog
pkgdown::build_news()

# to update reference page
pkgdown::build_reference()

# to update vignettes
pkgdown::build_articles()
```