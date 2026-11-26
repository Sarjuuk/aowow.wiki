# Migrations

## Spawn points rework
* [ad61bf389b4af752dff6f227d44a0d5df8bcb522](https://github.com/Sarjuuk/aowow/commit/ad61bf389b4af752dff6f227d44a0d5df8bcb522)
* [ca77aefde48cf78459b484c29a45b161c95a7661](https://github.com/Sarjuuk/aowow/commit/ca77aefde48cf78459b484c29a45b161c95a7661)

Userdata for points not determined by TC (virtual) in `aowow_spawns_override` were moved into `aowow_spawns_override_DEPRECATED`.  
Known affected points are areatigger teleporter destination coordinates. 

Mediation:
1) Run the updater.  
  `php aowow -u`
2) Apply query.  
   ```sql
   INSERT INTO `aowow_spawns_override` (`type`, `typeGuid`, `areaId`, `floor`, `revision`)
       SELECT d.`type`, a.`guid`, d.`areaId`, d.`floor`, d.`revision`
       FROM `aowow_spawns_override_DEPRECATED` d
       JOIN `aowow_areatrigger_spawns` a ON a.`typeId` = -d.`typeGuid` AND (a.`flags` & 1)
       WHERE d.`type` = 503;
   ```
3) If exists, migrate other custom userdata in a similar fashion.  
4) Drop temporary table.  
   ```sql
   DROP TABLE `aowow_spawns_override_DEPRECATED`;
   ```

---