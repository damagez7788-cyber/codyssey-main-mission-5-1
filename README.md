# 직접 만든 Mini Redis — 강준권

코디세이 본과정 5-1. Python 3.10 이상, 표준 라이브러리만 사용합니다.
작성·실행 지원: 루미짱(Codex). 네트워크 서버나 실제 Redis 호환 전체 구현은 아닙니다.

## 실행과 확인

```sh
python3 main.py
python3 -m unittest discover -s tests -v
```

첫 명령은 이 폴더의 진입 파일을 실행합니다. `mini-redis>`는 입력 대기 상태입니다. 두 번째 명령의 `-m unittest`는 표준 검사 실행기, `discover -s tests`는 tests 폴더에서 검사를 찾기, `-v`는 검사별 상세 결과 표시입니다. `OK`는 자동 검사 통과, `FAILED`는 실패입니다. quit/exit 또는 Ctrl+C/EOF로 끝냅니다. 데이터는 메모리에만 있고 종료하면 사라집니다.

## 구조와 선택 이유

- linked_list.py: Node의 prev/next와 머리·꼬리를 유지합니다. 알려진 노드 삭제·앞 이동 O(1), 순회 O(n). 앞뒤 끝과 빈 리스트도 처리합니다.
- hash_map.py: UTF-8 바이트를 직접 FNV-1a 64비트로 계산하고 체인법으로 충돌을 처리합니다. 평균 조회·삽입·삭제 O(1), 최악 O(n). 삽입 후 적재율이 0.75를 넘으면 버킷을 2배로 만들고 전체 키를 재배치합니다. **버킷 배열은 인덱스 접근·len·순회만** 하며 append/pop/insert를 쓰지 않습니다.
- min_heap.py: 배열 최소 힙 push/pop O(log n), peek O(1). heapq 등으로 대신하지 않습니다.
- commands.py: shlex로 인용 문자열을 읽고 6개 기본 명령을 해석합니다. 명령만 대소문자를 무시하며 키는 구분합니다. 오류의 명령 이름은 입력 대소문자를 보존합니다.

내장 dict·set·collections·hash 및 키 검색용 in/index/count를 사용하지 않습니다. 검사의 참조 모델은 별도 tests에만 있습니다. 해시 함수는 보안용 암호 해시가 아니며 학습용입니다.

## 명령과 예상 출력 예시

```text
SET name "강 준권"  → OK
GET name            → "강 준권"
EXISTS name         → (integer) 1
DBSIZE              → (integer) 1
KEYS                → 1) "name"
DEL name            → (integer) 1
GET name            → (nil)
KEYS                → (empty array)
gEt                 → (error) ERR wrong number of arguments for 'gEt' command
Oops                → (error) ERR unknown command 'Oops'
```

위는 사용 예시이며 실제 실행 결과는 evidence에 저장합니다. KEYS 순서는 해시 버킷 순서라 삽입 순서를 보장하지 않습니다. 유니코드·공백 포함 문자열을 지원하고 출력 인용·줄바꿈은 JSON 규칙으로 이스케이프합니다.

## 검증과 학습

tests는 충돌·삭제 후 이웃 보존·리사이즈·양방향 연결·최소 힙·명령 오류를 검사합니다. 고정 난수 2,000회 해시 연산을 참조 모델과 대조합니다. 자동 정적 검사는 금지 내장 자료구조·hash 호출을 점검합니다.

질문: 충돌이 생겨도 키를 찾는 이유는? 0.75 초과 시 재배치가 필요한 이유는? 이중 연결 리스트에서 현재 노드를 O(1)에 삭제하려면 어떤 정보가 필요한가? 힙의 부모와 자식 인덱스는?

코디세이 공식 평가 요청은 별도 단계입니다. 보너스 자료구조는 필수 구현 범위에서 제외했습니다.
