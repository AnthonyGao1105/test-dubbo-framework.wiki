# Welcome to the test-dubbo-framework wiki!

引用framework后，用户创建dubbo接口测试用例就可以规范化模块化
所有的测试类都继承于BaseTest，同时在Resources下添加applicationContext 配置文件，主要配置dubbo服务的一些信息比如：
${dubbo.application.name}
${dubbo.registry.address}
${dubbo.consumer.timeout}
${dubbo.protocol.port}
${dubbo.protocol.name}
<dubbo:reference id="userService" interface="com.anthony.user.api.UserService"   />

## ### 测试项目采用三层架构模型：
model，dao，testcase
所有的模块dao都继承于BaseDao
package com.anthony.dubbo.test.dao;

import com.mysql.jdbc.CallableStatement;
import com.mysql.jdbc.Connection;
import com.anthony.test.framework.model.User;
import org.springframework.jdbc.datasource.DriverManagerDataSource;

import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.List;

/**
 * 
 * @author anthony
 * @date Jul 11, 2017
 * @updateTime 1:31:43 PM
 */
public class UserDao extends BaseDao{

	public void userDao() {
			User user = (User) query("com.anthony.models.UserMapper.selectUserByID", 62);
			System.out.println(user.getUserAddress());
			System.out.println(user.getUserName());
			System.out.println(user.getPhone());
	}

	public User queryUser(int userId) {
			User user = (User) query("com.anthony.models.UserMapper.selectUserByID", userId);
			return user;
	}

	public User queryUserByPhone(String phone) {
			User user = (User) query("com.anthony.models.UserMapper.selectUserByPhone", phone);
			return user;
	}


	public List<?> queryAllUser(int userId) {
			List<?> users = (List<?>) query("com.anthony.models.UserMapper.selectAllUser",userId);

			return users;
	}

	public int deleteUserByID(int userId) {
			int result = delete("com.anthony.models.UserMapper.deleteUserByID", userId);
			return result;
	}
	

	public int deleteUserByPhone(String phone) {
			int result = delete("com.anthony.models.UserMapper.deleteUserByPhone", phone);
			return result;
	}

	public int deleteIdentityByName(String name) {
			
			return delete("com.anthony.models.UserMapper.deleteIdentityByName", name);
	}

	public int insertUser(User user) {
			
			return insert("com.anthony.models.UserMapper.insertUser", user);
	}

	public List<?> queryUserProfileIdentity() {

			return (List<?>) query("com.anthony.models.UserMapper.selectUserProfileIdentity", null);
	}

	public List<?> selectUserByName(String name) {

			return (List<?>) query("com.anthony.models.UserMapper.selectUserByName", name);
	}

	public int countOfUsers(String phone) {
			int result =Integer.parseInt(String.valueOf(query("com.anthony.models.UserMapper.countUsersByPhone", phone)));
			return result;
	}

}




model定义操作参数
package com.anthony.test.model;

/**
 * 
 * @author anthony
 * @date Jul 12, 2017
 * @updateTime 4:38:24 PM
 */
public class UserModel {
	private int id;
	private String userName;
	private String userAge;
	private String userAddress;
	private String phone;
	private String password;
	private String salt;
	private int countOfusers;

	public int getCountOfusers() {
		return countOfusers;
	}

	public void setCountOfusers(int countOfusers) {
		this.countOfusers = countOfusers;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getUserName() {
		return userName;
	}

	public void setUserName(String userName) {
		this.userName = userName;
	}

	public String getUserAge() {
		return userAge;
	}

	public void setUserAge(String userAge) {
		this.userAge = userAge;
	}

	public String getUserAddress() {
		return userAddress;
	}

	public void setUserAddress(String userAddress) {
		this.userAddress = userAddress;
	}

	public String getPhone() {
		return phone;
	}

	public void setPhone(String phone) {
		this.phone = phone;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public String getSalt() {
		return salt;
	}

	public void setSalt(String salt) {
		this.salt = salt;
	}
}

然后在Resources下的application配置文件中定义所有数据库的操作实体
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.anthony.models.UserMapper">
    <resultMap id="UserMap" type="com.anthony.test.model.UserModel">
        <result column="id" property="id" jdbcType="BIGINT"/>
        <result column="user_name" property="userName" jdbcType="VARCHAR"/>
        <result column="user_age" property="userAge" jdbcType="VARCHAR"/>
        <result column="user_address" property="userAddress" jdbcType="VARCHAR"/>
        <result column="phone" property="phone" jdbcType="VARCHAR"/>
        <result column="password" property="password" jdbcType="VARCHAR"/>
        <result column="salt" property="salt" jdbcType="VARCHAR"/>
    </resultMap>
    <select id="selectUserByID" parameterType="int" resultMap="UserMap">
       select * from `t_user` where id = #{id}
    </select>
    <select id="selectAllUser" parameterType="String" resultMap="UserMap">
        select * from `t_user`
    </select>
    <update id="updateUserByID" parameterType="User" >
        update t_user set phone=#{phone} where  id = #{id}
    </update>
    <delete id="deleteUserByID" parameterType="int">
        delete from `t_user` where id = #{id}
    </delete>
    <insert id="insertUser" parameterType="User">
        insert into `t_user`(id, phone, password,salt)
        values(#{id}, #{phone}, #{password}, #{salt})
    </insert>
    
</mapper>