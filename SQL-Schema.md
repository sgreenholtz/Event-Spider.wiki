```
USE eventspider;
USE EventSpiderTest; (Test Database)

CREATE TABLE IF NOT EXISTS Users (
user_id INT AUTO_INCREMENT,
email VARCHAR(255) UNIQUE,
pass VARCHAR(255) NOT NULL,
roles INT,
PRIMARY KEY (user_id)
);

CREATE TABLE IF NOT EXISTS Profile (
    user_id INT(11),
    first_name varchar(50),
    last_name varchar(100),
    photo_path varchar(255),
    PRIMARY KEY (user_id)
);

CREATE TABLE IF NOT EXISTS Events (
event_id INT AUTO_INCREMENT,
title VARCHAR(255),
url VARCHAR(255),
description TEXT,
start_date DATE,
start_time TIME,
end_time TIME,
venue_address VARCHAR(255),
city VARCHAR(255),
state VARCHAR(30),
postal_code VARCHAR(30),
source_id INT,
PRIMARY KEY (event_id)
);

CREATE TABLE IF NOT EXISTS UserSavedEvents (
user_id INT,
event_id INT,
PRIMARY KEY (user_id, event_id)
);

CREATE TABLE IF NOT EXISTS Sources (
source_id INT AUTO_INCREMENT,
source_name VARCHAR(225),
source_url VARCHAR(225),
API TINYINT,
RSS TINYINT,
rss_url VARCHAR(225),
PRIMARY KEY (source_id)
);
```