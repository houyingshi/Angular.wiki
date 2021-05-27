一、安装开发环境
```
npm install -g typescript
npm install -g @angular/cli
```

二、创建hello-world项目

创建项目
```
ng new angular2-hello-world
```

查看新建项目的目录结构
```
cd angular2-hello-world
sudo apt install tree
tree -F -L 1
```

```
.
├── angular.json
├── karma.conf.js
├── node_modules/
├── package.json
├── package-lock.json
├── README.md
├── src/
├── tsconfig.app.json
├── tsconfig.json
└── tsconfig.spec.json

2 directories, 8 files

```

查看src目录里的结构
```
cd src
tree -F
```

启动应用,可以在http://localhost:4200查看运行结果
```
ng serve
```

创建hello-world组件
```
ng-generate component hello-world
```

在hello-world.component.ts中定义新的组件
```
//导入依赖
import { Component, OnInit } from '@angular/core';

//通过注解声明控件的选择器和相关的文件url
@Component({
  selector: 'app-hello-world',
  templateUrl: './hello-world.component.html',
  styleUrls: ['./hello-world.component.css']
})

//组件的数据模型
export class HelloWorldComponent implements OnInit {

  constructor() { }

  ngOnInit(): void {
  }

}
```

在hello-world.component.html中定义模板
```
<p>mango, hello-world works!</p>

```

为了使用新增加的组件，我们把<app-hello-world>标签添加到app.component.html中。
```
<h1>
  <app-hello-world></app-hello-world>
</h1>
```

执行 ng serve查看执行效果

三、创建展示用户的user-item指令

生成指令组件
```
mango@mango:~/angular2-hello-world$ ng generate component user-item
CREATE src/app/user-item/user-item.component.css (0 bytes)
CREATE src/app/user-item/user-item.component.html (24 bytes)
CREATE src/app/user-item/user-item.component.spec.ts (641 bytes)
CREATE src/app/user-item/user-item.component.ts (286 bytes)
UPDATE src/app/app.module.ts (585 bytes)
```

为组件声明并初始化一个name字段
```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-user-item',
  templateUrl: './user-item.component.html',
  styleUrls: ['./user-item.component.css']
})
export class UserItemComponent implements OnInit {
  name: string,

  constructor() { 
    this.name = 'mango';
  }

  ngOnInit(): void {
  }

}

```
在模板中显示变量name的值
```
<p>
    {{name}} welcome  into Angular world.
</p>
```
将app-user-item添加到app.component.html中，查看浏览器执行结果。

四、创建用户列表user-list指令

创建新组件
```
mango@mango:~/angular2-hello-world$ ng generate component user-list
CREATE src/app/user-list/user-list.component.css (0 bytes)
CREATE src/app/user-list/user-list.component.html (24 bytes)
CREATE src/app/user-list/user-list.component.spec.ts (641 bytes)
CREATE src/app/user-list/user-list.component.ts (286 bytes)
UPDATE src/app/app.module.ts (677 bytes)

```
在组件中声明并初始化names数组
```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-user-list',
  templateUrl: './user-list.component.html',
  styleUrls: ['./user-list.component.css']
})
export class UserListComponent implements OnInit {
  names: string[];
  constructor() { 
    this.names = ['mango', 'pear', 'grap', 'apple'];
  }

  ngOnInit(): void {
  }

}

```

在组件的模板中递归遍历names数组
```
<ul>
    <li *ngFor="let name of names">Hello {{name}}</li>
</ul>
```

将组件添加app.component.html中，查看浏览器执行结果。

五、组合使用user-item和user-list

修改user-item的name参数使用外部输入
```
import { Component, OnInit, Input } from '@angular/core';

@Component({
  selector: 'app-user-item',
  templateUrl: './user-item.component.html',
  styleUrls: ['./user-item.component.css']
})
export class UserItemComponent implements OnInit {
  @Input()
  name!: string;

  constructor() { 
    
  }

  ngOnInit(): void {
  }

}

```

修改user-list的模板
```
<ul>
    <app-user-item *ngFor="let name of names" [name]="name"></app-user-item>
</ul>

```

保存查看浏览器执行情况。