**expression**
```
{{"Hello," + "AngularJS"}} //--> Hello,AngularJS
{{2 + 2}} //--> 4
```

**Model View**
```
<input type="text" ng-model="text" />
<p>Text is {{text}}</p>
```

**module**
```
// ประกาศ
var app = angular.module('application', []);//ชื่อโมดูล, โมดูลที่เกี่ยวข้อง

// เรียกใช้
ng-app="ชื่อ Module"
```

**image**
```
$scope.person = {
        name: 'Pai',
        image: 'image/person/pai.jpg'
};

<img ng-src="{{person.image}}" />
```