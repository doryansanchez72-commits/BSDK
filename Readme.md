# :rocket: bSDK

[![C](https://img.shields.io/badge/lang-C-blue?style=flat-square)](https://shields.io)
[![Termux](https://img.shields.io/badge/env-Termux-green?style=flat-square)](https://shields.io)
[![Estado](https://img.shields.io/badge/estado-vivo-orange?style=flat-square)](https://shields.io)

Un `.bpp` entra, sale C, `cc` hace magia y ya tienes binario. :sparkles:

```mermaid
graph LR
    A[archivo.bpp] --> B[bsdk]
    B --> C[C temporal]
    C --> D[binario nativo]
    
