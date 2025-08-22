import boto3

lambda_client = boto3.client('lambda')

# Criar uma função Lambda
lambda_client.create_function(
    FunctionName='minha-funcao',
    Runtime='python3.8',
    Role='arn:aws:iam::123456789012:role/service-role/minha-funcao',
    Handler='index.handler',
    Code={'ZipFile': b'...'}
)

# Invocar uma função Lambda
response = lambda_client.invoke(FunctionName='minha-funcao')
print(response['Payload'].read().decode('utf-8'))
