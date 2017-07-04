```
{{ข้อมูล | filter ที่ใช้}}
ng-repeat="ข้อมูล in Array | filter ที่ใช้"
```
```
<div ng-app>
     <p>My money:{{55555|currency}}</p><!--ผลลัพท์ 55,555 $-->
     <p>My money:{{55555|currency:'บาท'}}</p><!--ผลลัพท์ 55,555 บาท-->
     <p>My money:{{55555|currency:' '}}</p><!--ผลลัพท์ 55,555-->
</div>
```