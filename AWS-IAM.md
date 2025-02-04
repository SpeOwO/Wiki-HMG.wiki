- Authentication(인증)
- Authorization(권한)

- User(IAM)
    - AWS 리소스에 액세스 권한이 부여된 사용자
    - Account + ID + PW
- Group
    - User 모음
    - Group Policy User에 적용
- Role
    - User or AWS에 임시로 덮어씌우기
    - User에게 Role 할당하면 모든 Policy 무시하고 Role에 할당된 Policy 사용
    - User는 여러 개의 Role에 Available하지만, 1개씩만 사용 가능.
- Policy
    - Action Allow/Deny json으로 정의

Action 발생 시 모든 정책 중 Deny 먼저 check, 이후 Allow check하여 액션 승인