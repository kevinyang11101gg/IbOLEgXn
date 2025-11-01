# 前言

欢迎来到基于SSM的酒类销售管理系统项目。该项目旨在为酒类销售行业提供一个高效、易用、稳定的管理系统，以便更好地管理产品、库存、订单及客户信息。以下是本项目的详细介绍。

# 内容介绍

本项目基于Java语言，采用Spring、SpringMVC和MyBatis框架进行开发，前端技术主要包括JS、Vue和CSS3。系统具有以下功能模块：

1. 产品管理：包括产品添加、修改、删除和查询等功能。
2. 库存管理：实时显示库存数量，支持库存预警、出库和入库操作。
3. 订单管理：实现订单查询、创建、修改和删除等功能。
4. 客户管理：管理客户信息，包括添加、修改、删除和查询等功能。
5. 数据报表：生成各类报表，帮助管理者了解企业运营状况。

# 技术介绍

- 语言：Java
- 使用框架：Spring、SpringMVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven: apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

# 核心代码

以下是项目中的一个核心代码片段，展示了如何使用MyBatis实现产品查询功能：

```java
// ProductMapper.xml
<select id="selectProductList" resultType="Product">
    SELECT * FROM product
    <where>
        <if test="name != null and name != ''">
            AND name LIKE CONCAT('%', #{name}, '%')
        </if>
        <if test="categoryId != null">
            AND category_id = #{categoryId}
        </if>
    </where>
</select>

// ProductMapper.java
public interface ProductMapper {
    List<Product> selectProductList(@Param("name") String name, @Param("categoryId") Integer categoryId);
}

// ProductService.java
public List<Product> findProducts(String name, Integer categoryId) {
    return productMapper.selectProductList(name, categoryId);
}
```

# 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

# 项目截图

![封面图片](https://img10.360buyimg.com/ddimg/jfs/t1/326273/16/10674/202820/68acac37F837390dd/f685754a6eebc319.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/337895/2/1741/39231/68acac0fF764d329a/4c954e8726cc0179.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/336615/19/1721/156555/68acac10F62959a30/5d205f5ee856a9db.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/332445/39/4243/39058/68acac10Fd6d0a10f/6ebf45e1655cc0ca.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/322223/7/11571/38350/68acac10F8e5111d7/36f28daadae47d3e.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/328774/19/10967/106377/68acac11Fdab2ac03/7b1f6ad7585d4298.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/323828/3/10958/69824/68acac12F771edf43/ac83ddd0e66d8fb0.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/327818/1/11175/52833/68acac12F1ce7806b/294258b1f4b08c46.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/331849/22/4230/49081/68acac13F9071e850/da6df8af001383f8.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/333499/15/4108/53948/68acac14Fc9f2f782/65b311e77bfb8f33.jpg)

