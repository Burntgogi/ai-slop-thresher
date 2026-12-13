# 기여 안내 / Contributing

## 한국어

### 문제 제보

윤문 결과에 문제가 있거나 설치·배포 스크립트가 의도와 다르게 동작하면 GitHub Issue를 열어 주세요.

- **윤문 문제**: 원문 한국어 텍스트, 실제 출력, 기대한 동작(보존해야 했던 사실·조건·어조), 사용한 하네스와 버전을 함께 적어 주세요. 개인정보나 비공개 원문은 마스킹해서 올려 주세요.
- **설치·도구 버그**: OS, Python 버전, 실행한 명령과 오류 원문을 첨부해 주세요.

### PR 전 로컬 확인

`skills/`와 `integrations/`를 수정한 뒤에는 아래 검사를 실행해 주세요.

```bash
python -B -m unittest discover -s tests -v
python -B evaluation/run_checks.py
python -B scripts/distribute.py check
```

`plugins/ai-slop-thresher/`는 원본에서 생성되는 결과물이므로 직접 수정하지 말고 `python -B scripts/distribute.py build`로 갱신하세요.

---

## English

### Reporting issues

Open a GitHub Issue for editing regressions or installation/tooling bugs.

- **Editing issues**: include the original Korean text (redacted if private), actual output, expected behavior (facts, conditions, or tone that should be preserved), and the harness/version used.
- **Tooling bugs**: include OS, Python version, command run, and error output.

### Local checks before opening a PR

Run the repository checks locally:

```bash
python -B -m unittest discover -s tests -v
python -B evaluation/run_checks.py
python -B scripts/distribute.py check
```

Do not edit generated files under `plugins/ai-slop-thresher/` directly; update `skills/` or `integrations/` and regenerate with `python -B scripts/distribute.py build`.
