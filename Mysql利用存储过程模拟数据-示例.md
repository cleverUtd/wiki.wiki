方法一：
```
drop procedure add_click;
DELIMITER //
    create PROCEDURE add_click()
    BEGIN
        DECLARE num INT DEFAULT (SELECT count(1) FROM t_ad_click);
        DECLARE `key` VARCHAR(100);
        DECLARE `appid` VARCHAR(100);
        DECLARE `data` VARCHAR(200);
        DECLARE count INT DEFAULT 1;
       
        SET @exedata = "";
        WHILE num < 200000 DO
            SET `key` = CONCAT('key', num);
            SET appid = CONCAT('appid', num);
            SET `data` = CONCAT('data', num);
            
            IF length(@exedata) > 0 THEN
            SET @exedata = CONCAT(@exedata,',');
            END IF;
            SET @exedata=concat(@exedata,"('",`key`,"','",appid,"','",`data`,"')");
            IF count % 1000 = 0
            THEN 
                SET @exesql =concat("insert into t_ad_click(`key`,app_id, `data`) values ", @exedata);
                prepare stmt from @exesql;
                execute stmt;
                DEALLOCATE prepare stmt;
                SET @exedata = "";
            END IF;
            SET num = num + 1;
            SET count = count + 1;
        END WHILE;
        IF length(@exedata)>0 
        THEN
            SET @exesql =concat("insert into t_ad_click(`key`,app_id, `data`) values ", @exedata);
            prepare stmt from @exesql;
            execute stmt;
            DEALLOCATE prepare stmt;
        END IF; 
    END //
DELIMITER ;
```

方法二：

```
DELIMITER ;;
CREATE PROCEDURE `add_click_1`()
BEGIN        
        declare num int default (SELECT count(1) FROM t_ad_click_bak);
        SET @count = num;
        while(num < 100000000) do
            insert into t_ad_click_bak(`key`, app_id, `data`) select concat('key',@count := @count + 1),'appid','data' from t_ad_click_bak limit 1000; 
            set num = num + 1000;
        end while;
        
END;;
DELIMITER ;
```