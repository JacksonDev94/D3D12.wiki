1. 학습한 내용을 글쓰기를 통해서 더 논리적으로 재구성하여 잘 이해하기 위해서
2. 교재가 없더라도 나중에 필요하면 스스로 복습하기 위해서
3. 가까운 사람에게 정보를 공유하기 위해서


***

교재에는 DirectX 라이브러리를 링크하기 위한 방법을 짧게 소개하고 있다.

#pragma comment(lib,"d3dcompiler.lib")
#pragma comment(lib,"D3D12.lib")
#pragma comment(lib,"dxgi.lib")

코드를 작성하면 프로젝트 속성 > 링커 > 의존성(종속성) 추가를 대신할 수 있다.
