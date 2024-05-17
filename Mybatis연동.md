# 목차
1. [resource 폴더구조](#1.-resource-폴더구조)
2. [Mybatis‐config.xml](#2.-mybatisconfigxml)
3. [MybatisTemplate.java](#3.-mybatistemplatejava)
---

# 1. resource 폴더구조
```
└─main
    ├─generated
    ├─java
    │  └─com
    │      └─justdo
    │          └─fruitfruit
    │              ├─common
    │              │  └─constant
    │              ├─controller
    │              ├─model
    │              │  ├─dao
    │              │  ├─dto
    │              │  └─service
    │              ├─run
    │              └─view
    └─resources
        ├─config
        └─sql
            ├─ 액터별  폴더명
            └─warehouse -- 창고관리자 
```



# 2. Mybatis‐config.xml
```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <properties resource="config/connection-info.properties"/>
    <settings>
        <!-- 데이터베이스 칼럼명 형태인 A_COLUMN을 CamelCase형태의 자바 프로퍼티명 형태인 aColumn으로 자동으로 매핑하도록 함 -->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
        <!-- JDBC타입을 파라미터에 제공하지 않을때 null값을 처리한 JDBC타입을 명시 -->
        <setting name="jdbcTypeForNull" value="NULL"/>
    </settings>
    <typeAliases>
        <!-- 지정한 패키지 하위의 모든 클래스를 소문자로 시작하는 별칭으로 등록-->
        <package name="com.justdo"/>
    </typeAliases>

    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="${driver}"/>
                <property name="url" value="${url}"/>
                <property name="username" value="${username}"/>
                <property name="password" value="${password}"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <!-- resource폴더안에서 Mapper.xml파일까지의 경로 표시 -->
        <!-- 사용하는 Mapper.xml 파일을 <mapper>태그로 추가 필요 -->
        <mapper resource="sql/warehouse/WarehouseMapper.xml"/>
    </mappers>
</configuration>
```



# 3. MybatisTemplate.java
```
package com.justdo.fruitfruit.common;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.IOException;

public class MyBatisTemplate {

    private static SqlSessionFactory sqlSessionFactory;
    static {
        // mybatis-config.xml파일경로를 resources폴더 이후의 경로로 작성
        String resource = "config/mybatis-config.xml"; 
        try {
            sqlSessionFactory =  new SqlSessionFactoryBuilder().build(
                    Resources.getResourceAsStream(resource));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    public static SqlSession getSqlSession(){
        return sqlSessionFactory.openSession(false);
    }
}
```
