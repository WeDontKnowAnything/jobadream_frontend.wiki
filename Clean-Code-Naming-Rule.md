### 1. **변수, 클래스명 : 명사(None)**

```jsx
class: FeatureExtract (X)
class: FeatureExtractor (O)

var: work (X)
var: worker (O)
```

### 2. 변수, 클래스명 : 관사X, to(2)를 제외한 전치사 가능한 생략

```jsx
var: a_cat (X)
var: cat (O)

var: the_number_of_worker (X)
var: num_workers (O)

class: Seq2seq
function: sentence_to_id()
var: char2id
```

### 3. iterators : 단수와 복수 구분

```python
items = [1,2,3,4,5]

for item in items: # 아이템들 중에 아이템
    print(item)
```

### 4. 함수명 : 동사+명사

```jsx
function: id() (X)
function: get_id() (O)
```

### 5. Boolean 타입 변수 : is_boolean

- is_ 접두사(prefix)를 사용

```python
is_human = True    # 사람인지 아닌지
is_animal = False  # 동물인지 아닌지
is_exist = True    # 존재하는지 안하는지
is_final_data = False  # 마지막 데이터인지 아닌지
...
```