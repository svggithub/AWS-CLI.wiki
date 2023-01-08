Welcome to the AWS-CLI wiki!

# Get AWS Caller Identity/Account ID 
`aws sts get-caller-identity`

`aws sts get-caller-identity | jq -r '.Account'`

`AWS_ACCOUNT_ID=$(aws sts get-caller-identity | jq -r '.Account')`

# Get AWS IAM  Account Password Policy : 
_AWS Console : IAM -> Account Settings -> password policy_ 

`aws iam get-account-password-policy` 

`aws iam get-account-password-policy | jq '.PasswordPolicy'`

`aws iam get-account-password-policy | jq -r '.PasswordPolicy' | jq -r '.MaxPasswordAge'`

`aws iam get-account-password-policy | jq -r '.PasswordPolicy.MaxPasswordAge'`

# UPDATE AWS Account IAM password Policy

> > > > `aws iam update-account-password-policy \
> > > >       --require-uppercase-characters \
> > > >       --require-lowercase-characters \
> > > >       --require-numbers \
> > > >       --require-symbols \
> > > >       --password-reuse-prevention 12 \
> > > >       --max-password-age 90 \
> > > >       --minimum-password-length 14`