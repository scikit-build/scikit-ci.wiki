_:warning: This page is currently out-of-date and may contain errors but is retained for historical reference._

-------

Secure environment variables can be added in two ways:
* using the project settings UI
* using the TravisCI cli

## using the project settings UI

![travisci-adding-secure-env-variable-ui-1](https://user-images.githubusercontent.com/219043/42722212-13204d48-8716-11e8-8481-2d928fcf36d0.png)

## using the TravisCI cli

Source: https://github.com/jcfr/docker-travis-cli#readme

* First, pull the dockerized version of the CLI

  ```bash
  curl https://raw.githubusercontent.com/jcfr/docker-travis-cli/master/travis-cli.sh \
    -o ~/bin/travis-cli && \
  chmod +x ~/bin/travis-cli
  ```

* Then, encrypt:

  ```bash
  travis-cli encrypt --repo org/repo SECRET="123"
  ```

* Finally, add a section like the following at the end of `.travis.yml` where `xxxxxxxx` corresponds to the encrypted `SECRET=123`:

  ```yaml
  env:
    global:
      - FOO=BAR
      - secure: "xxxxxxxx"
      - secure: "yyyyyyyy"
  ```
