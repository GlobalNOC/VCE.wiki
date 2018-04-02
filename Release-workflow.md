## Release workflow

- Update [version number](https://semver.org/) in `vce.spec` and `lib/VCE.pm`
- Create a pull request including the new version number in the commit subject
- After all github checks pass merge into master
- Run jenkins project `VCEIntegration` and verify all tests pass
- Install lastSuccessful rpm on stage machine
- Verify all [manual tests](https://iu.box.com/s/sxikbrthq78ean8wyx4ga6yz165q5idy) pass
- Deploy new rpm to internal and public repositories