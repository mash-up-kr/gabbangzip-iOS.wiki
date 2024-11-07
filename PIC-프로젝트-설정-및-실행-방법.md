# 🤖 프로젝트 설정 및 실행
1. `make bootstrap`
  - 최초 클론 시 터미널에서 한번만 실행하면 됩니다.
  - Bundler & fastlane & npm & grunt & mise & development Cert, Provisioning 설치
  - 설치 중 워닝 시 해당 워닝 메시지 명령어를 기입하여 진행합니다.
2. `make generate`
  - Tuist를 이용한 워크스페이스 및 프로젝트 생성하는 과정입니다.
  - swiftLint를 적용해두어 기존 tuist generate를 사용해도 되지만, 아래와 같이 사용하셔야 합니다.
    
    `TUIST_ROOT_DIR=$PWD tuist generate`
  - 가급적이면 해당 `make generate`로 프로젝트 생성하시길 권장드립니다.

