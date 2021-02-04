# Welcome to the Az_WebApp_Terraform wiki!

Each cloud service providers like AWS, Azure or Google cloud provide its own way to create resources required for hosting the application. Terraform provides a possible way to create resources on different cloud providers without gettting tied up into there specific propritery way to create resources.

                                                               
Client ----------> Azure Gateway ------> Load Balancer ------> VMs--------> DB
                                                               
## On MAC OS

### Install Terraform using Homebrew
`$ brew tap hashicorp/tap`

`$ brew install hashicorp/tap/terraform`

Requires xcode to be installed, install latest xcode from appstore
<br>
May require to install gcc as well.

`$ brew install gcc` 

`$ xcode-select --install` 

`$ brew install --build-from-source gcc`