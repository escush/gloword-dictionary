# gloword-dictionary

Gloword의 오프라인 한·영 사전 파일입니다. Gloword 데스크톱 앱의 **환경설정 › 사전**에서 내려받아, 인터넷 없이 낱말을 찾습니다.

사전 파일은 [Releases](https://github.com/escush/gloword-dictionary/releases)에 있습니다. 앱은 `releases/download/dict-v1/manifest.json`을 읽고, 그 파일에 적힌 크기와 sha256으로 내려받은 파일을 확인합니다.

| 파일 | 내용 | 낱말 | 크기 (gzip / 설치 후) | 라이선스 |
|---|---|---|---|---|
| `dict-basic-v1.sqlite.gz` | 기본 사전: 국어, 한영, 영한, 영영, 유의어·반의어 | 229,778 | 27.8 MB / 65.7 MB | CC BY-SA 4.0 |
| `dict-ext-v1.sqlite.gz` | 확장 사전: 우리말샘 | 1,108,607 | 120.8 MB / 325.1 MB | CC BY-SA 2.0 KR |
| `manifest.json` | 파일 목록, 크기, sha256 | | | CC0 |

## 출처

| 자료 | 저작자 | 라이선스 | 들어 있는 곳 |
|---|---|---|---|
| [한국어기초사전](https://krdict.korean.go.kr/) | 국립국어원 | [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/) | 기본 |
| [우리말샘](https://opendict.korean.go.kr/) | 국립국어원 | [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/) | 확장 |
| [Open English WordNet](https://en-word.net/) (2025) | Open English WordNet contributors | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 기본 |
| [Wiktionary](https://en.wiktionary.org/) 한국어 항목 ([kaikki.org](https://kaikki.org/) 추출본) | Wiktionary contributors | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | 기본 |

국립국어원 자료는 국립국어원 사이트에서 받은 XML(2026년 6월)을 보관한 [spellcheck-ko/korean-dict-nikl](https://github.com/spellcheck-ko/korean-dict-nikl)에서 가져왔습니다.

**이 사전은 국립국어원, Open English WordNet, Wiktionary가 만들거나 검토하거나 보증한 것이 아닙니다.**

## 원본에서 바꾼 점

- **공통**
  - XML/JSON을 SQLite 데이터베이스 한 파일로 바꾸고 gzip으로 압축했습니다.
  - 표제어마다 찾기용 키를 더했습니다(소문자, 띄어쓰기와 `- ^ · _ . '` 없앰).
  - 영어 대역어와 뜻에서 영한 색인을 만들었습니다.
- **한국어기초사전**
  - 영어 대역어만 남기고, 다른 외국어 대역어는 넣지 않았습니다.
  - 예문은 뜻마다 하나만 넣었습니다.
  - 발음 소리 파일의 주소와 접사(`-가` 등)는 넣지 않았습니다.
  - 관계어는 비슷한말·반대말만 남겼습니다.
- **우리말샘**
  - 옛말과 접사·어미(`-`로 시작하거나 끝나는 표제어)는 넣지 않았습니다.
  - group_code가 같은 뜻을 한 표제어로 묶었습니다.
  - 예문은 뜻마다 하나만 넣고, 표제어 표시 `{…}`는 없앴으며, 예문 출처 표기는 넣지 않았습니다.
  - 관계어는 비슷한말·반대말만 남기고, 동형어 번호(`-001`)와 붙임표를 없앴습니다.
- **Open English WordNet:** 뜻풀이, 예문 하나, 같은 synset의 낱말(유의어), 반의어만 넣었습니다.
- **Wiktionary:** 한국어 표제어의 영어 뜻, 예문 하나, 유의어·반의어만 넣었습니다.

만드는 도구: Gloword의 `tools/dict-build.js`.

## 라이선스

- **기본 사전** (`dict-basic-v1.sqlite.gz`): **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)**. 한국어기초사전(CC BY-SA 2.0 KR), Wiktionary(CC BY-SA 4.0), Open English WordNet(CC BY 4.0) 자료가 함께 들어 있어서 파일 전체를 이 라이선스로 배포합니다.
- **확장 사전** (`dict-ext-v1.sqlite.gz`): **[CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/)**.
- 이 저장소의 문서와 `manifest.json`: CC0.

다시 배포하거나 고쳐 쓸 때는 위 출처를 함께 밝히고 같은 라이선스로 배포해야 합니다. 자세한 내용은 [LICENSE](LICENSE)를 보세요.

---

Offline Korean–English dictionary packs for the Gloword desktop app.

Sources:
- Basic Korean Dictionary and Urimalsaem © National Institute of Korean Language (CC BY-SA 2.0 KR)
- Open English WordNet (CC BY 4.0)
- Wiktionary, via kaikki.org (CC BY-SA 4.0)

The basic pack is distributed under CC BY-SA 4.0 and the extended pack under CC BY-SA 2.0 KR. The packs are not produced or endorsed by any of the sources. Changes from the originals are listed above.
