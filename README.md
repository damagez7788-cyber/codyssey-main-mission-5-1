# 직접 만든 Mini Redis — 강준권

코디세이 본과정 5-1. Python 3.10 이상, 표준 라이브러리만 사용합니다.
네트워크 서버나 실제 Redis 호환 전체 구현은 아닙니다.

## 과제 목표와 확인 위치

아래는 과제에서 연습하는 내용을 구현과 실행 기록에 연결한 설명입니다. 각 항목 끝에서 평가자에게 보여줄 자료를 바로 열 수 있습니다.

### 1. 키로 값을 저장하고 찾기

키는 값을 찾는 이름표입니다. `SET`으로 저장하고 `GET`으로 읽고 `DEL`로 지웁니다. 해시 맵은 이름표를 저장 위치로 바꿔 전체 자료를 처음부터 훑는 일을 줄입니다.

**평가자에게 보여줄 곳**

명령 실행 기록의 저장과 조회 결과를 보여줍니다. [해시 맵 구현](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/hash_map.py) · [실제 명령 기록](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/repl.txt#L13-L15)

### 2. 해시가 겹칠 때 처리하고 자료구조 비교하기

서로 다른 키가 같은 위치로 계산되는 일을 충돌이라고 합니다. 해시 맵은 같은 위치에 속한 자료에서 정확한 키를 찾아 원하는 값을 고릅니다. 자료가 늘 때 순차 검색과 어떻게 달라지는지 비교했습니다.

**평가자에게 보여줄 곳**

해시 맵 코드와 비교 기록을 보여줍니다. [비교 기록](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/hash-comparison.md?plain=1#L3-L10) · [자료구조 실행 기록](https://github.com/damagez7788-cyber/codyssey-main-mission-5-1/blob/main/evidence/structures.txt)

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
