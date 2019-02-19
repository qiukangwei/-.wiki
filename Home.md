Welcome to the - wiki!

Mysql数据库如果要实现事务功能,需要在建表时声明ENGINE = InnoDB

foreign key (columnName1) references table_name(columnName2) on delete cascade on update cascade 可以实现columnName1根据table的column2属性进行同步更新及删除