# amaea-model
Developing an ABM model to analyze food environments

## Supporting documents

- [PSEUDOCODE — HOUSEHOLD FOOD PROCUREMENT PLANNING](https://docs.numerique.gouv.fr/docs/d34e0cb7-cc60-4428-8cf1-ce42acf63910/)
- [AMAEA ODD](https://docs.numerique.gouv.fr/docs/c0c4cd2d-057c-4fc2-9854-2f3c1b0cbc63/)

## How to install it

1. [Install Cormas](https://cormas.org/download).
2. In Cormas, open **Cormas > Models**, then choose **Load > From Git…**.
3. Paste this into **URL**, then press **Install**:

   ```
   https://github.com/JoaquinAmeller/amaea-model:v1.0.0
   ```

Or execute this in a Playground (select it and press Ctrl+D, or Cmd+D on Mac):

```smalltalk
CMWorkspace currentOrChoose
    installModelFrom: 'https://github.com/JoaquinAmeller/amaea-model:v1.0.0'
```

This installs AmaeaModel v1.0.0, which is read-only. To change the model, install its latest code: use the same URL without `:v1.0.0`.

### Version v0.1.0

This version was made before Cormas workspaces. Load it with Cormas v0.98, in a fresh Pharo image, by executing this in a Playground:

```smalltalk
"Install Cormas"
Metacello new
    repository: 'github://cormas/cormas:v0.98';
    baseline: 'Cormas';
    load.

"Install this model"
Metacello new
    baseline: 'AmaeaModel';
    repository: 'github://JoaquinAmeller/amaea-model:v0.1.0';
    load
```
