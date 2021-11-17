[back to Overview](Home)

## Final steps for administrator

The application assumes that you will be running this service on a real domain, with a TLS certificate to enable HTTPS connections. The domain you enter in the deployment template parameters should be one that's available to use, and you or your network administrator should be able to create DNS records for that domain. Two DNS records will be necessary to complete the setup, and the endpoints for those DNS records are produced when the deployment template is run.

### Create DNS Record

The first DNS record you will need to create is the domain name your service will actually use. This is what you entered as the `DomainName` parameter before you ran the deploy 

### Validate SSL Certificate


----

[Previous](Run-deploy-template) | _End_
