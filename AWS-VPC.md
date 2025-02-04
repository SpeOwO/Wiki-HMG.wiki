<h1>Virtual Private Cloud</h1>
<ul>
<li>가상 사설 네트워크(사설망)</li>
<li>일반적으로 인터넷에서 사설망 접근이 제한되어 있고, 내부적으로는 Private IP로 통신</li>
<li>반드시 Region 내에 생성</li>
<li>일반적으로 10.0.0.0/16</li>
<li>VPC와 Public 인터넷 통신 조건
<ol>
<li>
<p>Internet gateway(igw, NAT+ role)</p>
</li>
<li>
<p>Public IP</p>
</li>
<li>
<p>Route Table 수정</p>
<ul>
<li>VPC 생성 시 main Route Table 생성. (10.0.0.0/16 → local)</li>
<li>0.0.0.0/0 → igw</li>
</ul>
</li>
<li>
<p>Security group 정의</p>

  | Security Group | NACL(Network Access Control List)
-- | -- | --
Unit | Instance | Subnet
Default Rule | All Deny(Allow 지원) | All Open(Allow/Deny 지원)
State | Stateful | Stateless
Rule Evaluation Order | All | Evaluation by order number


<ul>
<li>Security Group은 인바운드 트래픽에 대한 response 트래픽이 자동으로 허용</li>
<li>NACL은 인바운드 트래픽에 대한 응답 트래픽을 관리하지 않기 때문에 아웃바운드 트래픽도 따로 허용해주어야 함</li>
<li>Security Group:Instance는 다대 다로 매칭 가능</li>
<li>Security Group Chaining 가능(Security Group에 대한 허용)</li>
</ul>
</li>
</ol>
</li>
</ul>
<!-- notionvc: f36c43b6-a4f6-4b1b-8ad8-c35d432b04b0 -->