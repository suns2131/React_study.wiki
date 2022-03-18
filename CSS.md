# CSS
 ### Selector(선택자)
  - 스타일을 적용할 대상을 선택하기 위해 선택자를 사용함.
  - 선택자의 종류 
    - 전체 : 스타일을 적용할 대상이 **HTML 문서 전체**로 설정
    ```js
    <style>
        * { background-color : blue}
    <style>
    ```
    - HTML 요소 : 스타일을 적용할 대상이 **특정 HTML 요소**로 설정 
    ```js
    <style>
        div { CSS 스타일 세팅 };
    </style>
    ```
    - ID : 스타일을 적용할 대상이 **지정한 ID**를 가지고 있는 요소로 설정
    ```js
    <style>
        #id {CSS 스타일 세팅 };
    </style>
    ```
    - class : 스타일을 적용할 대상이 **지정한 class명**를 가지고 있는 요소로 설정
    ```js
    <style>
        .classname { CSS 스타일 세팅 };
    </style>
    ```
    - Group  : 스타일을 적용할 대상이 입력한 **여러 대상**으로 설정
    ```js
    <style>
         div, #id, .classname { CSS 스타일 세팅 };
    </style>
    ```
    - 수도 클래스 : 스타일을 적용할 대상이 **요소의 특정한 상태**로 설정<br>
      ex) button: hover > 버튼요소에서 버튼에 커서가 올라가 있는상태 
    ```js
    <style>
        button:hover { CSS 스타일 세팅 };
    </style>
    ```

 ### Gird 시스템 
 ### CSS 사칙연산 