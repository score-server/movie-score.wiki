<h1>Installation</h1>
<div>
    <h3>Required</h3>
    <ul>
        <li>MySql Server</li>
        <li>Java JDK 8+</li>
        <li>Maven</li>
    </ul>
</div>
<br>
<div>
    <ol>
        <li>
            Clone Repo:
            <pre>git clone https://github.com/Wetwer/movie-db-api.git</pre>
        </li>
        <li>
            Edit File src/main/resources/application.properties
            <pre>spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://[mysql_url]/moviesdb (default)
spring.datasource.username=root
spring.datasource.password=[root_psw]
server.port=[port]
</pre>
        </li>
        <li>
            Create Database moviesdb
            <pre>create database moviesdb</pre>
        </li>
        <li>
            Build Project with Maven
            <pre>mvn clean install -DskipTests</pre>
        </li>
        <li>
            Run
            <pre>java -jar target/movie-db-api-0.0.1.jar</pre>
        </li>
    </ol>
</div>
