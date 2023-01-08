# Enable Termination Protection to A Stack 

`aws cloudformation update-termination-protection --stack-name "$BUCKET_STACK" --enable-termination-protection`

# AWS CF Stack DEPLOY

`aws cloudformation deploy --stack-name "$BUCKET_STACK" \
    --template-file templates/aws/cloudformation/account-buckets.yaml \
    --parameter-overrides \
        pProjectName=$PROJECT_NAME`

#AWS CF Stack Status Complete or not Check 

`aws cloudformation describe-stacks --stack-name $BUCKET_STACK | jq -r '.Stacks[].StackStatus'`