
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
**ng-controller**
ฟหกด
```
ng-controller="ชื่อของ Controller as ชื่อเรียกในส่วนนี้(Alias)"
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