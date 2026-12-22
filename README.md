# 직접 만든 Mini Redis — 강준권

코디세이 본과정 5-1. Python 3.10 이상, 표준 라이브러리만 사용합니다.
네트워크 서버나 실제 Redis 호환 전체 구현은 아닙니다.

## 과제 목표와 확인 위치

**이름으로 값을 찾는 작은 저장소** · 인용문은 코디세이의 과제 목표 원문입니다.

작은 키·값 저장소에서 이름표인 **키**를 입력하면 저장했던 **값**을 찾아줍니다. 두 키가 같은 칸에 들어가는 실험부터 실제 명령의 출력까지 순서대로 확인합니다.

### 1. 문자열을 저장할 칸 번호로 바꾸는 해시 함수

> 해시 함수가 입력을 받아 인덱스를 만드는 과정을 자기 구현 코드로 설명할 수 있다.

**쉽게 이해하기**

‘커피’라는 이름으로 가격을 찾는다고 가정합니다. 이름이 키, 가격이 값입니다. 저장할 때와 찾을 때 같은 규칙으로 칸 번호인 인덱스를 계산하면 첫 칸부터 뒤질 필요가 없습니다.

**구현 원리**

**해시 함수**는 키를 일정한 규칙으로 숫자로 바꿉니다. 구현한 FNV-1a 방식은 키를 UTF-8 바이트로 나누고, 각 바이트를 앞의 계산값과 비트 단위로 섞은 뒤 정해진 수를 곱합니다. 매번 아래쪽 64비트만 남깁니다.

**예시와 확인 방법**

이 숫자를 저장 칸인 **버킷**의 개수로 나눈 나머지가 칸 번호입니다. 버킷이 8개면 번호는 0부터 7까지입니다. 저장할 때와 읽을 때 같은 함수를 사용하므로 모든 칸을 처음부터 찾을 필요가 없습니다.

**관련 소스코드**

- [문자열에서 해시값 계산 · `hash_map.py` 12~16줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py#L12-L16)
- [조회할 칸 선택 · `hash_map.py` 18~23줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py#L18-L23)
- [저장할 칸 선택 · `hash_map.py` 30~35줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py#L30-L35)

### 2. 서로 다른 키가 같은 칸에 들어왔을 때

> 충돌을 체이닝으로 해결하는 방식과 버킷 안의 구조를 그렇게 선택한 이유를 설명할 수 있다.

**쉽게 이해하기**

한 칸에 두 이름이 배정돼도 먼저 저장한 값을 잃으면 안 됩니다. 같은 칸 안에서 이름을 하나씩 비교해 일치하는 값만 꺼냅니다. 이 칸을 버킷이라고 부릅니다.

**구현 원리**

두 키가 같은 칸 번호를 얻는 일을 **충돌**이라고 합니다. 한 칸에 여러 항목을 줄로 연결하는 **체이닝**을 사용했습니다. 각 항목은 원래 키와 값, 다음 항목의 위치를 기억합니다. 같은 칸에서도 원래 키를 비교해 찾기 때문에 다른 키의 값을 덮어쓰지 않습니다.

**예시와 확인 방법**

실험에서 키 `5`와 `14`가 모두 0번 칸에 들어갔습니다. 두 값이 각각 `first`와 `second`로 조회되고 첫 키를 지운 뒤에도 `second`가 남는지 확인합니다. 연결 방식은 중간 항목을 지울 때 앞뒤의 연결만 바꾸면 된다는 장점이 있습니다.

**관련 소스코드**

- [항목의 구조 · `hash_map.py` 2~5줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py#L2-L5)
- [충돌 처리와 삭제 · `hash_map.py` 30~53줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py#L30-L53)
- [충돌 실험 · `evidence/structures.txt` 3~4줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/structures.txt#L3-L4)

### 3. 키가 늘어날 때 버킷을 넓히고 값을 보존하는 방법

> 저장한 키가 늘어났을 때 버킷을 넓히는 절차와 그 과정에서 값을 잃지 않는 이유를 설명할 수 있다.

**쉽게 이해하기**

칸 수가 바뀌면 같은 키도 새 칸 번호를 받을 수 있습니다. 기존 칸의 모든 키와 값을 읽어 다시 배치한 뒤 예전 키로도 같은 값을 찾을 수 있어야 합니다.

**구현 원리**

키 개수를 버킷 수로 나눈 값이 0.75를 넘으면 버킷을 두 배로 늘립니다. 한 칸에 긴 줄이 생기면 원하는 키를 찾는 데 시간이 걸리기 때문입니다. 예를 들어 8칸에 서로 다른 키 7개를 넣으면 16칸으로 늘어납니다.

**예시와 확인 방법**

칸 수가 달라지면 나머지도 달라질 수 있어 키마다 새 위치를 다시 계산합니다. 옮기기 전에 다음 항목의 위치를 `following`에 보관하므로 기존 연결을 바꿔도 남은 항목을 잃지 않습니다. 테스트에서 키 200개의 값을 다시 읽어 확인합니다.

**관련 소스코드**

- [확장과 재배치 · `hash_map.py` 35~44줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py#L35-L44)
- [키 200개 재조회 · `tests/test_store.py` 28~30줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/tests/test_store.py#L28-L30)
- [확장 후 보존 결과 · `evidence/structures.txt` 5줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/structures.txt#L5)

### 4. 이중 연결 리스트에서 삽입·삭제·이동이 빠른 이유

> 이중 연결 리스트의 삽입, 삭제, 이동이 한 번에 끝나는 이유를 노드의 연결 구조로 설명할 수 있다.

**쉽게 이해하기**

A와 C 사이에 B를 넣으면 A의 다음과 C의 이전을 B로 바꿉니다. B도 양옆을 기억합니다. 위치를 이미 알면 목록 길이에 관계없이 주변 연결만 고치면 됩니다.

**구현 원리**

**노드**는 값 한 개와 이웃의 위치를 담는 단위입니다. 이중 연결 리스트에서는 각 노드가 앞과 뒤를 모두 기억하고 리스트가 맨 앞과 맨 뒤를 기억합니다. 양 끝에 추가하거나 위치를 아는 노드를 지울 때는 주변 연결만 고칩니다.

**예시와 확인 방법**

`a → b → c`에서 가운데 `b`를 빼면 `a`와 `c`가 연결됩니다. 이어 `c`를 맨 앞으로 옮기면 `c → a`가 됩니다. 노드를 이미 알고 있을 때 바꾸는 연결 수는 길이와 무관해 **O(1)**입니다. 값만 가지고 위치부터 찾는 시간은 별도입니다.

**관련 소스코드**

- [앞뒤에 추가 · `linked_list.py` 11~22줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/linked_list.py#L11-L22)
- [삭제와 맨 앞 이동 · `linked_list.py` 23~33줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/linked_list.py#L23-L33)
- [정방향·역방향 결과 · `evidence/structures.txt` 1~2줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/structures.txt#L1-L2)

### 5. 명령을 자료구조에 연결하고 잘못된 입력 처리하기

> 구현한 자료구조 위에 키와 값을 다루는 명령어를 구현한 방법과, 잘못된 입력에 정해진 형식으로 응답하게 만든 방법을 설명할 수 있다.

**쉽게 이해하기**

입력한 명령이 요구하는 단어 수를 먼저 생각합니다. 저장에는 이름과 값이 모두 필요하고 조회에는 이름만 필요합니다. 잘못된 명령 다음에 정상 명령도 처리되는지 확인합니다.

**구현 원리**

터미널에서 입력한 한 줄을 명령과 인자로 나눕니다. `SET`은 키와 값을 저장하고 `GET`은 값을 읽습니다. `DEL`은 삭제, `EXISTS`는 존재 확인, `DBSIZE`는 개수 확인, `KEYS`는 키 목록 조회를 맡습니다. 필요한 인자 수를 먼저 검사해 잘못된 입력으로 저장소가 바뀌지 않게 했습니다.

**예시와 확인 방법**

실행 기록에서 `DEL name` 다음의 `GET name`은 값이 없다는 `(nil)`을 반환합니다. 모르는 명령 `Oops`와 키를 생략한 `gEt`는 서로 다른 오류를 반환합니다. 값이 없는 경우와 명령을 잘못 쓴 경우를 구분할 수 있습니다.

**관련 소스코드**

- [명령 해석과 오류 처리 · `commands.py` 18~47줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/commands.py#L18-L47)
- [입력과 실제 응답 · `evidence/repl.txt` 1~22줄](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/repl.txt#L1-L22)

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

## 단일 파일의 제약과 해시 선택 실험

main.py는 프롬프트와 출력, Store.execute는 명령 파싱·이름 정규화·인자 수 확인과 호출, HashMap은 버킷과 체인, LinkedList와 MinHeap은 각각 링크와 우선순위 불변식만 담당합니다. 모두 한 파일에 넣으면 REPL 변경이 내부 구조와 섞이고, 충돌·단일 노드·빈 힙을 독립 실행하기 어려워지며 다른 저장소에서 자료구조를 재사용하려면 CLI 코드도 끌어오게 됩니다. 기존 [테스트·실행 확인](verification.md)의 충돌·리사이즈·REPL 검증과 이 비교를 같이 읽을 수 있습니다.

충돌 시 UTF-8 해시 → 버킷 번호 계산 → 연결 노드에서 원문 키 비교 → 없으면 체인 끝까지 확인합니다. 재배치는 용량이 바뀌어 인덱스가 달라지므로 기존 엔트리의 포인터만 새 버킷으로 잇습니다. 별도 체인은 삭제가 간단하지만 링크 저장과 긴 체인 비용이 있습니다. 개방 주소법은 배열 지역성을 살리는 대신 빈 자리 탐색과 삭제 표식, 높은 적재율 관리가 필요합니다. 최소 힙 삽입·최솟값 삭제는 평균/최악 O(log n) 범위이고 peek는 O(1)입니다.

기본 8버킷은 빈 저장소와 소량의 키에 필요한 배열을 작게 유지하지만, 7번째 고유 키부터 재배치 비용이 생깁니다. 1,000개까지 들어올 것이 분명하면 2,048버킷으로 시작해 0.75 적재율 이하를 유지하고 리사이즈를 줄일 수 있습니다. 빈 저장소가 많은 환경에서는 큰 배열이 낭비입니다. 같은 접두어·숫자가 몰리는 키로 [FNV-1a와 바이트 합 비교](evidence/hash-comparison.md)를 실행했습니다. 이는 정해진 표본 비교이며 외부 입력의 모든 분포나 실행 시간을 대표하지 않습니다.
