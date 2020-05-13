---WIP---
Contributing guidelines and rules

## Technologies

* Golang: minimum version Go 1.14
* Linters: https://github.com/golangci/golangci-lint v1.26.0   
```
   GO111MODULE=on go get github.com/golangci/golangci-lint/cmd/golangci-lint@v1.26.0
   golangci-lint -v
```

* CI/CD: Github Actions (TODO make the config)
* Logging: https://godoc.org/github.com/sirupsen/logrus
* Errors: our own custom errors, see common/errors/

## Procedures 
* protect Git branches of (master and all release*) https://help.github.com/en/github/administering-a-repository/about-protected-branches
* restrict from pushing directly to master https://help.github.com/en/github/administering-a-repository/configuring-protected-branches
* require at least one approval for a PR before merging https://help.github.com/en/github/administering-a-repository/about-required-reviews-for-pull-requests
* block PRs when Linters and Go Unit Tests fail
* enforce a Git linear history (only squash allowed) https://help.github.com/en/github/administering-a-repository/requiring-a-linear-commit-history

## Testing

* For unit testing: https://github.com/stretchr/testify , we enforce a minimum of 80% code coverage of non-generated code.
* Interface Mocks: TODO see if testify mocks can be automatically generated https://github.com/vektra/mockery and are good enough https://godoc.org/github.com/stretchr/testify/mock
* Integration tests: TODO find a Go library that allow Docker control from the tests

## Flow

1. Find or create an Issue
1. Make a PR related to the Issue number
1. A series of automated liners and tests will run to confirm the changes
1. A manual code review will be done

