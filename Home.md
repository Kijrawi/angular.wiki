
**expression example**
```
{{"Hello," + "AngularJS"}} //--> Hello,AngularJS
{{2 + 2}} //--> 4
```
**module**
```
// ประกาศ
var app = angular.module('application', []);//ชื่อโมดูล, โมดูลที่เกี่ยวข้อง

// เรียกใช้
ng-app="ชื่อ Module"
```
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
**class**
```
class="list-group-item"
```
```
$scope.search = function () {

        if ($scope.userId.length ||
            $scope.adminUserId.length ||
            $scope.eventObj ||
            $scope.channelCode.length ||
            $scope.dates.fromDate.length ||
            $scope.dates.toDate.length) {

            console.log("Trigger ES");
            $scope.searchEnabled = !$scope.searchEnabled;
            $rootScope.searchEnabled = !$rootScope.searchEnabled;
        }
        $scope.allExpanded = false;
        $scope.showAuditlogList = true;
        $scope.showUserEvenTimeline = false;

    }
```