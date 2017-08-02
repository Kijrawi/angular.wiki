```
{{ข้อมูล | filter ที่ใช้}}
ng-repeat="ข้อมูล in Array | filter ที่ใช้"
```
**Currency**
```
// Default is $
{{55555 | currency}} //--> $55,555.00
{{55555 | currency:'฿'}} //--> ฿55,555.00
{{5000.50 | currency:''}} //--> 5,000.50
```
**Date**
```
{{1288323623006 | date:'medium'}} //--> Oct 29, 2010 10:40:23 AM
{{1288323623006 | date:'yyyy-MM-dd HH:mm:ss Z'}} //--> 2010-10-29 10:40:23 +0700
{{1288323623006 | date:'MM/dd/yyyy @ h:mma'}} //--> 10/29/2010 @ 10:40AM
{{1288323623006 | date:"MM/dd/yyyy 'at' h:mma"}} //--> 10/29/2010 at 10:40AM
{{1288323623006 | date:"dd/MM/yyyy"}} //--> 29/10/2010
```

**Number**
```
// Default is 3
{{1234.56789 | number}}		1,234.568
{{1234.56789 | number:0}}	1,235
{{1234.56789 | number:2}}	1,234.57
```

**JSON**
```
{{person | json}}
```

**Lowercase**
```
{{"Hello,AngularJS" | lowercase}}	hello,angularjs
```

**Uppercase**
```
{{"Hello,AngularJS" | uppercase}}	HELLO,ANGULARJS
```

**limitTo**
```
{{"ABCDEFGHI" | limitTo: 5}}	ABCDE
{{[1, 2, 3, 4, 5, 6, 7, 8, 9, 10] | limitTo: 5}}	[1, 2, 3, 4, 5]
<div ng-repeat="person in persons | limitTo:2">
```

**orderBy**
```
<div ng-repeat="person in persons | orderBy:'age'">
<div ng-repeat="person in persons | orderBy:'age':'reverse'">
```