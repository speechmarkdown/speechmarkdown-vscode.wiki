Welcome to the speechmarkdown-vscode wiki!

When transpiling locally, the following command line packages the application into a VSIX extension.


1. Install vsce
```
npm install -g @vscode/vsce
```
2. Log in as WhetstoneTechnologiesInc
```
npx @vscode/vsce login WhetstoneTechnologiesInc
```
3. Supply the PAT from Azure Dev Ops with Marketplace publish rights
4. Publish the package
```
npx vsce publish
```
