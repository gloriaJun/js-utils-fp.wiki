강의 : 인프런 - 함수형 프로그래밍

### 순수함수
 - 들어온 인자가 같으면 항상 동일한 결과를 리턴한다.
 - 함수가 받은 인자 외에 다른 외부의 상태에 영향을 끼치지 않는다.
 - 리턴 값 외에는 외부와 소통할 수 없다
 - 순수함수의 조합으로 모듈화를 해가는 프로그래밍
 - 순사함수를 사용함으로써 오류를 줄이고 안정성을 높인다.
 - 모듈화 수준이 높다는 것은 생산성을 높이는 것을 의미한다.
   - 재사용성이 높아짐
   - 기획 변경에 대한 대응력이 높아진다.
- 순수 함수는 평가 시점이 중요하지 않다.
    - 언제 실행하더라도 항상 동일한 결과를 리턴한다.
    
#### Example
```javascript
/* 순수함수 */
function add(a, b) {
	return a + b;
}

function add2(obj, b) {
	return { val: obj.val + b };
}

/* 일급 함수 */
// - 함수를 값으로 다룰 수 있다. (런타임에 정의할 수 있고, 들고 다닐 수 있고, 원하는 시점에 평가할 수 있다.)
var f1 = function(a) { return a * a; };
var f2 = add;

// 어떤 함수를 인자로 넘겼는 지에 따라 결과가 달라진다.
function f3(f) {
  return f();
}


/* add_maker */
// 순수 + 일급 + 클로저 개념이 포함된 함수
function add_maker(a) {
	return function(b) {
		return a + b;
	}
}
var add10 = add_maker(10);
console.log(add10(20)); // 30

function f4(f1, f2, f3) {
   return f3(f1() + f2());
}

console.log(f4(
  function() { return 2; },
  function() { return 1; },
  function(a) { return a * a },
)); // 9
```