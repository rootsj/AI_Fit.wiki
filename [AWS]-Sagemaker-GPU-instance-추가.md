### Sagemaker 내에서 GPU Instance 이용시 다음의 에러 발생

- __에러__
> ResourceLimitExceeded: An error occurred (ResourceLimitExceeded) when calling the CreateTrainingJob operation: The account-level service limit 'ml.p2.8xlarge for training job usage' is 0 Instances, with current utilization of 0 Instances and a request delta of 1 Instances. Please contact AWS support to request an increase for this limit.

- 사용자의 실수로 인스턴스를 잘못 선택하여 많은 비용이 청구되는 것을 방지하기 위해 AWS에서 제한을 걸어 놓았다고 한다.
- sagemaker에서 gpu instance 는 ec2 gpu instance 설정과 별개이다.
- sagemaker의 gpu instance는 'ml.p2.xlarge'이다.
- 제한을 요청하고 담당자가 확인해주는데 24시간 ~ 48시간 기다려야 한다.
- sagemaker  이용자들은 이 부분을 확인하면 좋을 것이다.
- [AWS](https://console.aws.amazon.com/support/home#/) > open support caces > create case