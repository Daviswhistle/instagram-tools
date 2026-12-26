# 검증과 릴리스

- 개발과 PR은 Python 3.13.5 환경에서 로컬로 검사한다. `python -m pip install . ruff==0.16.2` 후 `ruff check instagram_tools tests`, `ruff format --check instagram_tools tests`, `python -m compileall -q instagram_tools tests`, 워크플로의 공개 API 검사와 `python -m unittest discover -v -s tests/regression`을 실행한다. Linux 레이아웃은 `xvfb-run -a -s "-screen 0 1366x768x24" python -m tests.regression.instagram_tools_layout_smoke`로 확인한다.
- 배포 승인 없이 Actions를 실행하거나 태그를 만들지 않는다. 승인된 `v*` 태그는 같은 커밋의 테스트와 Windows·macOS 빌드가 모두 통과해야 게시된다. 태그에서 수동 실행해도 게시될 수 있다. 실제 계정에 접근하지 않는다.
