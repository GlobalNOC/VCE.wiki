## Workflow

- Update [version number](https://semver.org/) in `vce.spec` and `lib/VCE.pm`
- Create a pull request including the new version number in the commit subject
- If not already created, create a github release draft with the proper version
- Verify all github checks pass
- Run jenkins project `VCEIntegration` and verify all tests pass 
- Merge into master
- Install lastSuccessful rpm on stage machine
- Verify all [manual tests](https://github.com/GlobalNOC/VCE/blob/master/t/etc/manual_testing.xlsx) pass
- Deploy new rpm to internal and public repositories
- Publish the prepared github release using the appropriate commit number
