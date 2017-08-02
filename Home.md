
```
{{"Hello," + "AngularJS"}} // Output: Hello,AngularJS
{{2 + 2}} // Output: 4
```
**module**
```
var app = angular.module('application', []);//ชื่อโมดูล, โมดูลที่เกี่ยวข้อง(จะกล่าวถึงในภายหลัง)
```
**ng-controller**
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