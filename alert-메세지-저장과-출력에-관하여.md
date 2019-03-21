alert메세지는 일회성이므로, 한번의 요청에만 유효한 life cycle을 가진 flash scope를 이용하는 것이 경제적이다.

다만, jsp에서 해당 값을 불러올 때 변수에 저장하여 사용한다면 scope 처리는 하지 않아야한다.
jstl에서는 변수를 flash scope에 저장할 수 없기 때문.

`<c:set var="mesg" value="${mesg}" scope="session"/>` // scope 삭제
`<c:if test="${!(empty mesg)}">`
	`<script>`
		`alert('${mesg}');`
	`</script>`
	`</c:if>`