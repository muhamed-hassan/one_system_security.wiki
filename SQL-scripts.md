# init_db.sql:

```
CREATE SCHEMA `system_security`;

USE `system_security`;

SOURCE D:/data_definition.sql

SOURCE D:/initialize_system_settings.sql
```

***

# data_definition.sql:

```
CREATE TABLE `system_security_configuration` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `jwt_secret` VARCHAR(250) NOT NULL,
  `jwt_expiration` INT UNSIGNED NOT NULL,
  `automated_system_name` VARCHAR(100) NOT NULL,
  PRIMARY KEY (`id`)
);

CREATE TABLE `unsecured_path` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `path` VARCHAR(100) NOT NULL,
  `system_security_configuration_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`path`),
  FOREIGN KEY (`system_security_configuration_id`) REFERENCES `system_security_configuration` (`id`)
);

CREATE TABLE `system_actor` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`type`)
);

CREATE TABLE `screen` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`name`)
);

CREATE TABLE `user` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(50) NOT NULL,
  `password` VARCHAR(100) NOT NULL,
  `name` VARCHAR(100) NOT NULL,
  `mobile` CHAR(11) NOT NULL,
  `email` VARCHAR(50) NOT NULL,
  `account_non_expired` bit(1) NOT NULL DEFAULT b'0',
  `account_non_locked` bit(1) NOT NULL DEFAULT b'0',
  `credentials_non_expired` bit(1) NOT NULL DEFAULT b'0',
  `enabled` bit(1) NOT NULL DEFAULT b'0',
  `system_actor_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`username`),
  UNIQUE KEY (`mobile`),
  UNIQUE KEY (`email`),
  FOREIGN KEY (`system_actor_id`) REFERENCES `system_actor` (`id`)
);

CREATE TABLE `granted_authority` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `system_actor_id` INT UNSIGNED NOT NULL,
  `screen_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`system_actor_id`) REFERENCES `system_actor` (`id`),
  FOREIGN KEY (`screen_id`) REFERENCES `screen` (`id`)
);

CREATE TABLE `web_service` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`name`)
);

CREATE TABLE `validator` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(100) NOT NULL,
  `web_service_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`name`, `web_service_id`),
  FOREIGN KEY (`web_service_id`) REFERENCES `web_service` (`id`)
);

CREATE TABLE `validation_rule` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `field_name` VARCHAR(100) NOT NULL,
  `validation_message` VARCHAR(5000) NOT NULL,
  `validator_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`field_name`),  
  FOREIGN KEY (`validator_id`) REFERENCES `validator` (`id`)
);

CREATE TABLE `textual_validation_rule` (
  `textual_validation_rule_id` INT UNSIGNED NOT NULL,
  `required_message` VARCHAR(5000) NOT NULL,
  `validation_regex_pattern` VARCHAR(150) NOT NULL,  
  FOREIGN KEY (`textual_validation_rule_id`) REFERENCES `validation_rule` (`id`)
);

CREATE TABLE `numeric_validation_rule` (
  `numeric_validation_rule_id` INT UNSIGNED NOT NULL,
  `validation_comparison_operator` VARCHAR(2) NOT NULL,
  `validation_threshold_value` FLOAT UNSIGNED NOT NULL,
  FOREIGN KEY (`numeric_validation_rule_id`) REFERENCES `validation_rule` (`id`)
);
```

***

# initialize_system_settings.sql:

```
INSERT INTO `system_security_configuration` (`jwt_secret`, `jwt_expiration`, `automated_system_name`) 
    VALUES ('QiiKLh_g0-CmQlx-foyJ0HA_Qnqk5hB5deXTiFCnLzs3NLSwjGzazVOiWEZvB3sCxyQiR2IQJcl5PAqfxzzF-69E18tozdtDXVKChEqT4gTIv66WGKGrfR_anOayiKoZ139CZ_RL0mv9bYYE18J0EdttknsNTR9s7ONc4DNs8Nc', 86400000, 'dummy_name_of_automated_system');

INSERT INTO `unsecured_path` (`path`, `system_security_configuration_id`)
    VALUES ('/authenticate', (SELECT `id` FROM `system_security_configuration`));
INSERT INTO `unsecured_path` (`path`, `system_security_configuration_id`)
    VALUES ('/system-actors', (SELECT `id` FROM `system_security_configuration`));
INSERT INTO `unsecured_path` (`path`, `system_security_configuration_id`)
    VALUES ('/users', (SELECT `id` FROM `system_security_configuration`));  

INSERT INTO `system_actor` (`type`) 
    VALUES ('user_a'), ('user_b');

INSERT INTO `screen` (`name`) 
    VALUES ('screen_name_x1'), ('screen_name_x2'), ('screen_name_x3'), ('screen_name_x4'), ('screen_name_x5'), ('screen_name_x6');

INSERT INTO `granted_authority` (`system_actor_id`, `screen_id`) 
    VALUES ( (SELECT `id` FROM `system_actor` WHERE `type` = 'user_a' ), (SELECT `id` FROM `screen` WHERE `name` = 'screen_name_x1' ) );
INSERT INTO `granted_authority` (`system_actor_id`, `screen_id`) 
    VALUES ( (SELECT `id` FROM `system_actor` WHERE `type` = 'user_a' ), (SELECT `id` FROM `screen` WHERE `name` = 'screen_name_x2' ) );
INSERT INTO `granted_authority` (`system_actor_id`, `screen_id`) 
    VALUES ( (SELECT `id` FROM `system_actor` WHERE `type` = 'user_a' ), (SELECT `id` FROM `screen` WHERE `name` = 'screen_name_x3' ) );
INSERT INTO `granted_authority` (`system_actor_id`, `screen_id`) 
    VALUES ( (SELECT `id` FROM `system_actor` WHERE `type` = 'user_b' ), (SELECT `id` FROM `screen` WHERE `name` = 'screen_name_x4' ) );
INSERT INTO `granted_authority` (`system_actor_id`, `screen_id`) 
    VALUES ( (SELECT `id` FROM `system_actor` WHERE `type` = 'user_b' ), (SELECT `id` FROM `screen` WHERE `name` = 'screen_name_x5' ) );
INSERT INTO `granted_authority` (`system_actor_id`, `screen_id`) 
    VALUES ( (SELECT `id` FROM `system_actor` WHERE `type` = 'user_b' ), (SELECT `id` FROM `screen` WHERE `name` = 'screen_name_x6' ) );        

INSERT INTO `web_service` ( `name` ) VALUES ( 'system-security' );

INSERT INTO `validator` ( `name`, `web_service_id` ) VALUES ( 'UserValidator',  (SELECT `id` FROM `web_service` WHERE `name` = 'system-security') );

INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'name', 'Name contains invalid characters which shall contain letters with minimum of 5 characters and maximum of 100 characters.', (SELECT `id` FROM `validator` WHERE `name` = 'UserValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'password', 'Password should be a mixture of at least 8 characters made of lower/upper case letters and digits.', (SELECT `id` FROM `validator` WHERE `name` = 'UserValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'mobile', 'Mobile contains invalid characters which shall be in the form of 07123456789.', (SELECT `id` FROM `validator` WHERE `name` = 'UserValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'email', 'Email format is invalid.', (SELECT `id` FROM `validator` WHERE `name` = 'UserValidator') );

INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'name' ), 'Name is required.', '[a-zA-Z\\ ]{5,100}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'password' ), 'Password is required.', '[a-zA-Z0-9]{8,}' );            
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'mobile' ), 'Mobile is required.', '(07)[0-9]{9}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'email' ), 'Email is required.', '[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+' );
```