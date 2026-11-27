# Migrations

> [!IMPORTANT]
> This guide covers a standard AoWoW installation. If you are running a customized setup, please take care to migrate your own changes and user data separately.

## Spawn points rework
* [ad61bf389b4af752dff6f227d44a0d5df8bcb522](https://github.com/Sarjuuk/aowow/commit/ad61bf389b4af752dff6f227d44a0d5df8bcb522)
* [ca77aefde48cf78459b484c29a45b161c95a7661](https://github.com/Sarjuuk/aowow/commit/ca77aefde48cf78459b484c29a45b161c95a7661)

Userdata for points not determined by TC (virtual) in `aowow_spawns_override` were moved into `aowow_spawns_override_DEPRECATED`.  
Known affected points are areatigger teleporter destination coordinates. 

Mediation:
1) Run the updater.  
  `php aowow -u`
2) Apply query (unique cases).  
   ```sql
   INSERT INTO `aowow_spawns_override` (`type`, `typeGuid`, `areaId`, `floor`, `revision`)
       SELECT d.`type`, a.`guid`, d.`areaId`, d.`floor`, d.`revision`
       FROM `aowow_spawns_override_DEPRECATED` d
       JOIN ( SELECT `typeId` FROM `aowow_areatrigger_spawns` WHERE (`flags` & 1) GROUP BY `typeId` HAVING COUNT(*) = 1 ) u
         ON u.`typeId` = -d.`typeGuid`
       JOIN `aowow_areatrigger_spawns` a ON a.`typeId` = u.`typeId` AND (a.`flags` & 1)
       WHERE d.`type` = 503;
   ```
3) If exists, resolve non-unique cases manually. The override data should only apply to one case per typeId.  
   ```sql
   SELECT a.`typeId`, a.`guid`, CONCAT("INSERT INTO `aowow_spawns_override` (`type`,`typeGuid`,`areaId`,`floor`,`revision`) VALUES (", d.`type`, ",", a.`guid`, ",", d.`areaId`, ",", d.`floor`, ",", d.`revision`, ");")
   FROM `aowow_spawns_override_DEPRECATED` d
   JOIN ( SELECT `typeId` FROM `aowow_areatrigger_spawns` WHERE (`flags` & 1) GROUP BY `typeId` HAVING COUNT(*) > 1 ) nu
     ON nu.`typeId` = -d.`typeGuid`
   JOIN `aowow_areatrigger_spawns` a ON a.`typeId` = nu.`typeId` AND (a.`flags` & 1)
   WHERE d.`type` = 503
   ORDER BY d.`typeGuid`, a.`guid`;
   ```
4) If exists, migrate other custom userdata in a similar fashion.  
5) Reapply spawns override userdata to spawns.  
   `php aowow --sql=spawns`
6) Drop temporary table, when migration was successful.  
   ```sql
   DROP TABLE `aowow_spawns_override_DEPRECATED`;
   ```

---
