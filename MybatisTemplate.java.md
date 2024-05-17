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