_:warning: This page is currently out-of-date and may contain errors but is retained for historical reference._

-------

This is can be achieved in two steps:
* encrypt the value `NAME=VALUE`
* add result to `appveyor.yml`

Step-by-step:

* Click on `Encrypt data`

![appveyor-adding-secure-env-variable-1](https://user-images.githubusercontent.com/219043/42722032-ef9bf528-8712-11e8-8797-fa56f9b4d800.png)

* Enter name and value to encrypt, then click `Encrypt`

![appveyor-adding-secure-env-variable-2](https://user-images.githubusercontent.com/219043/42722033-efb0b080-8712-11e8-830c-61e2f9935138.png)

* Update `appveyor.yml` adding  section like this one where `XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX` corresponds to the encrypted value displayed in the previous step:

```
environment:
  my_variable:
    secure: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```
