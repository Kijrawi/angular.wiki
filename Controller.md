**controller**
```
ng-controller="ชื่อของ Controller as ชื่อเรียกในส่วนนี้(Alias)"

// การประกาศตัวแปรใน controller โดยไม่ใช้ $scope ต้องใช้ this
this.name = "xyz";

// แสดงค่า name
{{Alias.name}}

// หรือใช้ $scope โดยการเพิ่มลงในพารามิเตอร์ของ controller
app.controller('myController', function ($scope) { });

// แสดงค่า name
{{name}}
```