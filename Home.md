Welcome to the AWS-CLI wiki!

# # Get AWS IAM  Account Password Policy
`aws iam get-account-password-policy` 

`aws iam get-account-password-policy | jq '.PasswordPolicy'`

## Get AWS Caller Identity
`aws sts get-caller-identity`

`aws sts get-caller-identity | jq -r '.Account'`