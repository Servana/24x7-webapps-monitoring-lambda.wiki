# Code Artifact Build and push to S3

This step is only required for manual step(not via Jenkins leveraging jenkinsfile)

```
    export AWS_DEFAULT_REGION = eu-west-1
    export BUCKET_NAME = some-bucket-name
    export NOTIFICATIONS = enable
    export LOGLEVEL = INFO
    export VERSION = 2.0.10
    fullPath=`pwd`
    sed -e "s~specify-region~$AWS_DEFAULT_REGION~g" \
        -e "s~s3-bucket-name~$BUCKETNAME~g" \
        -e "s~none~$NOTIFICATIONS~g" \
        -e "s~log-level~$LOGLEVEL~g" $fullPath/pinger_template.py > $fullPath/pinger.py
    zip -r pinger_$VERSION.zip . -x "cfn/*" -x "pinger_template.py" -x ".git/*" -x "pvenv/*" -x "Images/*"
    aws s3 cp pinger_$VERSION.zip s3://$BUCKETNAME/
    echo '{}' > state_machine
    aws s3 cp $fullPath/state_machine s3://$BUCKETNAME/ 

```