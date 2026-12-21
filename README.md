# lab1

==================================================
EXPERIMENT 6 – SELENIUM LOGIN FUNCTIONAL TESTING
==================================================

LoginFunctionalTest.java

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

import java.time.Duration;

import static org.junit.jupiter.api.Assertions.assertTrue;

public class LoginFunctionalTest {

    private WebDriver driver;
    private WebDriverWait wait;

    @BeforeEach
    public void setUp() {
        driver = new ChromeDriver();
        driver.manage().window().maximize();
        wait = new WebDriverWait(driver, Duration.ofSeconds(15));
    }

    @Test
    public void testValidUserLogin() {
        driver.get("https://vvce.ion-education.in/login");

        WebElement usernameField = wait.until(
            ExpectedConditions.visibilityOfElementLocated(
                By.xpath("//input[@type='text' or @name='username' or contains(@placeholder,'Username')]")
            )
        );

        WebElement passwordField = driver.findElement(
            By.cssSelector("input[type='password']")
        );

        WebElement loginButton = driver.findElement(
            By.xpath("//button[contains(normalize-space(),'Sign In') or @type='submit']")
        );

        usernameField.sendKeys("YOUR_VVCE_USERNAME");
        passwordField.sendKeys("YOUR_VVCE_PASSWORD");
        loginButton.click();

        boolean redirectedFromLogin = wait.until(
            ExpectedConditions.not(ExpectedConditions.urlContains("/login"))
        );

        assertTrue(redirectedFromLogin,
            "Login failed: user remained on the /login page.");
    }

    @AfterEach
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}


POM.XML

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.vvce.tests</groupId>
    <artifactId>SeleniumLoginTest</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>

        <!-- Selenium WebDriver Java Binding -->
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>4.27.0</version>
        </dependency>

        <!-- JUnit 5 for Test Execution and Assertions -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.4</version>
            <scope>test</scope>
        </dependency>

    </dependencies>
</project>


==================================================
EXPERIMENT 07 – JENKINS PIPELINE
==================================================

pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK25'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Naveen04jan/ven.git',
                    credentialsId: 'github-token'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        stage('Run Application') {
            steps {
                bat 'mvn exec:java -Dexec.mainClass="com.example.app.App"'
            }
        }
    }

    post {

        success {
            emailext(
                subject: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER}",
                body: "Build succeeded!\nCheck: ${BUILD_URL}",
                to: "naveenmys64@gmail.com"
            )
        }

        failure {
            emailext(
                subject: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}",
                body: "Build failed!\nCheck: ${BUILD_URL}",
                to: "naveenmys64@gmail.com"
            )
        }
    }
}


==================================================
EXPERIMENT 08 – POSTMAN REST API TESTING
==================================================

POST VALIDATION SCRIPT

pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Post created successfully", function () {
    let data = pm.response.json();
    pm.expect(data.title).to.eql("REST API Experiment");
});


PUT VALIDATION SCRIPT

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Post updated successfully", function () {
    let data = pm.response.json();
    pm.expect(data.title).to.eql("Updated REST API Title");
});


DELETE VALIDATION SCRIPT

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});


GET VALIDATION SCRIPT

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response contains post ID", function () {
    let data = pm.response.json();
    pm.expect(data.id).to.eql(1);
});


POST BODY

{
    "title": "REST API Experiment",
    "body": "Learning REST API using Postman",
    "userId": 1
}


PUT BODY

{
    "id": 1,
    "title": "Updated REST API Title",
    "body": "This post has been updated using PUT method",
    "userId": 1
}


==================================================
EXPERIMENT – SLACK INTEGRATION WITH JENKINS
==================================================

pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK25'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {

                slackSend(
                    channel: 'C0CP1FS9P5L',
                    color: '#439FE0',
                    message: " *STARTED:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] has started.\n<${env.BUILD_URL}|View Build>"
                )

                git branch: 'main',
                    url: 'https://github.com/Naveen04jan/ven.git',
                    credentialsId: 'Github-Token'

                echo 'Source code downloaded successfully'
            }
        }

        // Stage 2: Build the application
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        // Stage 3: Execute test cases
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        // Stage 4: Package the application
        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        // Stage 5: Run the application
        stage('Run Application') {
            steps {
                bat 'mvn exec:java -Dexec.mainClass="com.example.app.App"'
            }
        }
    }

    post {

        success {
            slackSend(
                channel: 'C0CP1FS9P5L',
                color: 'good',
                message: " *SUCCESS:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] built and ran successfully.\n<${env.BUILD_URL}|View Build>"
            )
        }

        failure {
            slackSend(
                channel: 'C0CP1FS9P5L',
                color: 'danger',
                message: " *FAILURE:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] failed.\n<${env.BUILD_URL}console|View Console Logs>"
            )
        }

        unstable {
            slackSend(
                channel: 'C0CP1FS9P5L',
                color: 'warning',
                message: " *UNSTABLE:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] finished with test warnings or failures.\n<${env.BUILD_URL}|View Build>"
            )
        }
    }
}
