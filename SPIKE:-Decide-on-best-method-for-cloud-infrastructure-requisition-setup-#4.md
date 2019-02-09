## Comparison Matrix
| Tool              | AWS Support | Ease of Use/Experience | Support for Continuous Deployment | ? |
| ----------------- | ----------- | ---------------------- | --------------------------------- | - |
| Terraform         | 💚          | 💛                     | 💚                                | 🏆 |
| Ansible           | 🧡          | 💚                     | 💛                                |
| CloudFormation    | 💚          | ❤️                      | 🧡                                |
| AWS CLI           | 💚          | ❤️                      | ❤️                                 |
| AWS Web GUI       | 💚          | 💚                     | 💀                                |

## Notes:
* For serverless applications, the [Serverless](https://serverless.com/) framework and CLI can build the project, and Terraform can still deploy it.
* If the application is built with serverless, bear in mind that region & zip filename must be consistent, including the zip delivered to S3.
* Terraform creates a state file that shows all current infrastructure:
  * It needs to be kept secret (no committing to repo) as it can contain secrets.
  * It should be stored remotely for preventing corruption.
  * [This is a good guide for that.](https://dev.to/frosnerd/continuous-delivery-on-aws-with-terraform-and-travis-ci-3914)
* [Example serverless Angular SPA](https://github.com/Ricool06/terraform-serverless-spa-example)
