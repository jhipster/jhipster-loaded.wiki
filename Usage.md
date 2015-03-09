# Gradle

In your build.gradle:

```
buildscript {
    repositories {
        mavenLocal()
        jcenter()
        maven { url "https://repo.spring.io/repo" } // for springloaded,etc
    }
    dependencies {
        classpath 'org.springframework.build.gradle:propdeps-plugin:0.0.6'
        classpath "io.spring.gradle:dependency-management-plugin:0.4.1.RELEASE"
        classpath('org.springframework.boot:spring-boot-gradle-plugin:1.2.0.RELEASE')
        classpath('org.springframework:springloaded:1.2.1.RELEASE')
//        classpath('org.springframework:springloaded:1.2.3.BUILD-SNAPSHOT')
    }
}

idea {
    module {
        inheritOutputDirs = false
        outputDir = file("$buildDir/classes/main/") // create files in the same dir as gradle
    }
}

// ... etc...
apply from: 'profile_dev.gradle'
// 
```

in 'profile_dev.gradle':

```
apply plugin: 'spring-boot'

configurations {
    runtimeAgent.extendsFrom runtime
}

dependencies {
     compile group: 'io.github.jhipster.loaded', name: 'core', version: jhipster_loaded_version
     runtime group: 'io.github.jhipster.loaded', name: 'agent', version: jhipster_loaded_version
}

springBoot {
    // when using spring loaded turn on noverify
    noverify = true
}

applicationDefaultJvmArgs = [
    "-Dfile.encoding=UTF-8",
    // if you need to debug java agents:
    "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5006"
]

bootRun {
    args = ["--spring.profiles.active=dev"]

    // BEGIN jhipster properties:
    systemProperty "hotReload.enabled", true
    systemProperty "hotReload.package.project", "com.myapp"
    systemProperty "hotReload.package.domain", "com.myapp.domain"
    systemProperty "hotReload.package.restdto", "com.myapp.web.rest"
    systemProperty "hotReload.watchdir[0]", "$buildDir/classes/main/"
    // END jhipster properties:
    systemProperty 'spring.profiles.active', 'dev'

    systemProperty "springloaded", "verbose;explain;plugins=io.github.jhipster.loaded.JHipsterPluginManagerReloadPlugin,io.github.jhipster.loaded.instrument.JHipsterLoadtimeInstrumentationPlugin"

}

```

# IntelliJ

Create Run/Debug configuration for your application. Select main class Application.

* Set 'Working directory' to '$MODULE_DIR$'
* Set following VM options:

```
-noverify
-javaagent:~/.m2/repository/org/springframework/springloaded/1.2.3.BUILD-SNAPSHOT/springloaded-1.2.3.BUILD-SNAPSHOT.jar
-Dspringloaded=plugins=io.github.jhipster.loaded.instrument.JHipsterLoadtimeInstrumentationPlugin,io.github.jhipster.loaded.JHipsterPluginManagerReloadPlugin
-DhotReload.enabled=true
-DhotReload.package.project=com.myapp
-DhotReload.package.domain=com.myapp.domain
-DhotReload.package.restdto=com.myapp.web.rest
-DhotReload.watchdir[0]=/opt/work/workspaces/myapp/build/classes/main
-Dserver.port=8090
```

please replace relevant paths to match location of your project and location of jar files

note: spring boot port is set to 8090