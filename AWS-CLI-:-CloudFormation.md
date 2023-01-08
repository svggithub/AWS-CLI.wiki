# List All Running Stacks ( Names Only ) 

`aws cloudformation describe-stacks | jq -r '.Stacks[].StackName'`

# Stack DEPLOY

`aws cloudformation deploy --stack-name "$BUCKET_STACK" \
    --template-file templates/aws/cloudformation/account-buckets.yaml \
    --parameter-overrides \
        pProjectName=$PROJECT_NAME`

# describe-stack : Stack Status 

`aws cloudformation describe-stacks --stack-name jenkins-test-jenkins-cluster-buckets | jq -r '.Stacks[].StackStatus'` `

`aws cloudformation describe-stacks --stack-name $BUCKET_STACK | jq -r '.Stacks[].StackStatus'`

# Statk Status FILTERS 
`'stackStatusFilter'  Member must satisfy constraint: [Member must satisfy enum value set: [REVIEW_IN_PROGRESS, CREATE_FAILED, UPDATE_ROLLBACK_FAILED, UPDATE_ROLLBACK_IN_PROGRESS, CREATE_IN_PROGRESS, IMPORT_ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_COMPLETE_CLEANUP_IN_PROGRESS, ROLLBACK_IN_PROGRESS, IMPORT_IN_PROGRESS, DELETE_COMPLETE, UPDATE_COMPLETE, UPDATE_IN_PROGRESS, DELETE_FAILED, IMPORT_COMPLETE, UPDATE_FAILED, DELETE_IN_PROGRESS, ROLLBACK_COMPLETE, ROLLBACK_FAILED, IMPORT_ROLLBACK_COMPLETE, UPDATE_COMPLETE_CLEANUP_IN_PROGRESS, CREATE_COMPLETE, IMPORT_ROLLBACK_FAILED, UPDATE_ROLLBACK_COMPLETE]]`

# describe-stack : Options 

> | jq -r '.Stacks[].StackStatus'

> | jq -r '.Stacks[].StackId'

> | jq -r '.Stacks[].StackName'

> | jq -r '.Stacks[].ChangeSetId'

> | jq -r '.Stacks[].Description'

> | jq -r '.Stacks[].Parameters'

> | jq -r '.Stacks[].CreationTime'

> | jq -r '.Stacks[].LastUpdatedTime'

> | jq -r '.Stacks[].Tags'

> | jq -r '.Stacks[].DisableRoleBack'

> | jq -r '.Stacks[].NotificationARNs'

> | jq -r '.Stacks[].RollbackConfiguration'

> | jq -r '.Stacks[].EnableterminationProtection'

> | jq -r '.Stacks[].DriftInformation'





 

# Enable Termination Protection to A Stack 

`aws cloudformation update-termination-protection --stack-name "$BUCKET_STACK" --enable-termination-protection`
