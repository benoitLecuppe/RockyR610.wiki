# DNF (know as dandified Yum) us the package manager of Rocky Linux
1. dnf group list available
> List all group of package available for install  
> DNF can manage group of package for example group of package relative to devlopment
2. dnf group list installed
> list the installed group
3. dnf group list available --verbose
> list the available group whith group id
4. dnf group install development OR dnf install @development
> install the group of development tool  
> use the id of the group not the fullname