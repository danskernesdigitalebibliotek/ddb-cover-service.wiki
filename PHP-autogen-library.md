# Generate api specification
```
bin/console api:openapi:export --spec-version=2 -y -o public/openapi/openapi.yaml
```

# Install with homebrew
```
brew cask install homebrew/cask-versions/adoptopenjdk8
brew install swagger-codegen
```

# Generate library from openapi specification.
```
swagger-codegen generate -i public/openapi/openapi.yaml -l php
```