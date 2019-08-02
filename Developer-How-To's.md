## Compilation of useful information for R-developers.

### Coding standards
https://github.com/Open-Systems-Pharmacology/Suite/blob/develop/CODING_STANDARDS_R.md

### Useful literature
- [**Advanced R** by Hadley Wickham](https://adv-r.hadley.nz/)

### Examples of "good" packages
Examples of packages that can serve as inspiration:
- [tidyverse](https://github.com/tidyverse)
- [PKPDsim](https://github.com/InsightRX/PKPDsim)

### Useful shortcuts

- Show all shortcuts: `Alt+Shift+K`
- Reload package:` Cmd + Shift + L`
- Navigate to: `Ctrl + .`
- Generate Doc: ` Ctrl + Shift + D`
- Run unit tests: `Ctrl + Shift + T`
- Navigate to implementation: `Mouse over + F2` or `CTRL + Mouse Click`
- Un-/Comment line/selection: `Ctrl + Shift + C`
- Multi-select: `CTRL+SHIFT+ALT+M`

### Profiling with R-Studio
Profiling of code can be done within R-Studio with the package `profvis`, a descirption of the process is given [here](https://support.rstudio.com/hc/en-us/articles/218221837-Profiling-with-RStudio). In short, pass the code to be profiled as argument to the function `profvis`:

```
profvis({
  data(diamonds, package = "ggplot2")

  plot(price ~ carat, data = diamonds)
  m <- lm(price ~ carat, data = diamonds)
  abline(m, col = "red")
})
```

### Graphics
- [Export to SVG](https://stackoverflow.com/questions/12226822/how-to-save-a-plot-made-with-ggplot2-as-svg)

### Setting up Linux environment for R development
1. #### Install Ubuntu
  * Download Ubuntu from https://ubuntu.com/download/desktop
  * Tutorial: https://www.youtube.com/watch?v=oyNjjzg-UXo
= >This is a very good intro to get ubuntu installed from scratch

2. #### Setup R and R Studio
  * Download R studio from [here](https://www.rstudio.com/products/rstudio/download/#download)
At the time of writing: `rstudio-1.2.1335-amd64.deb`

  * Then perform the followign commands
```
sudo apt-get install libopenblas-base r-base
sudo apt-get install gdebi
sudo gdebi rstudio-1.2.1335-amd64.deb
sudo apt-get install libcurl4-openssl-dev
sudo apt-get install libssl-dev
sudo apt-get install libxml2-dev libxslt-dev
```

3. #### Install devtools

  * Open R studio
  * Enter command

```R
install.packages("devtools")
```

4. #### Install .NET Core
[https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/sdk-current](https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/sdk-current)