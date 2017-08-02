**Expression**
```
{{"Hello," + "AngularJS"}} //--> Hello,AngularJS
{{2 + 2}} //--> 4
```

**Model View**
```
<input type="text" ng-model="text" />
<p>Text is {{text}}</p>
```

**Module**
```
// ประกาศ
var app = angular.module('application', []);//ชื่อโมดูล, โมดูลที่เกี่ยวข้อง

// เรียกใช้
ng-app="ชื่อ Module"
```

**Image**
```
$scope.person = {
        name: 'Pai',
        image: 'image/person/pai.jpg'
};

<img ng-src="{{person.image}}" />
```

**Submit**
```
<form ng-submit="ฟังก์ชั่น/เงื่อนไข">
```

