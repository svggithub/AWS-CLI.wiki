Welcome to the AWS-CLI wiki!

# Get AWS IAM  Account Password Policy : 
_AWS Console : IAM -> Account Settings -> password policy_ 

`aws iam get-account-password-policy` 

`aws iam get-account-password-policy | jq '.PasswordPolicy'`

`aws iam get-account-password-policy | jq -r '.PasswordPolicy' | jq -r '.MaxPasswordAge'`

`aws iam get-account-password-policy | jq -r '.PasswordPolicy.MaxPasswordAge'`

# Get AWS Caller Identity/Account ID 
`aws sts get-caller-identity`

`aws sts get-caller-identity | jq -r '.Account'`

`AWS_ACCOUNT_ID=$(aws sts get-caller-identity | jq -r '.Account')`