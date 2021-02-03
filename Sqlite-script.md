`CREATE TABLE "Backup" (`
	`"Id"	INTEGER NOT NULL UNIQUE,`
	`"GameId"	INTEGER NOT NULL,`
	`"GoogleDriveId"	TEXT,`
	`"TimeStamp"	INTEGER NOT NULL UNIQUE,`
	`"Note"	TEXT,`
	`"IsLiked"	INTEGER NOT NULL DEFAULT 0 CHECK("IsLiked" IN (0, 1)),`
	`"IsScheduled"	INTEGER NOT NULL DEFAULT 0 CHECK("IsScheduled" IN (0, 1)),`
	`PRIMARY KEY("Id" AUTOINCREMENT)`
`);`

`CREATE TABLE "Game" (`
	`"Id"	INTEGER NOT NULL UNIQUE,`
	`"Title"	TEXT,`
	`"SavefilePath"	TEXT,`
	`"BackupFolder"	TEXT,`
	`"IsCurrent"	INTEGER NOT NULL DEFAULT 0 CHECK(IsCurrent IN (0, 1)),`
	`PRIMARY KEY("Id" AUTOINCREMENT)`
`);`

`CREATE TABLE "GoogleDrive" (`
	`"Id"	INTEGER NOT NULL UNIQUE,`
	`"BackupId"	INTEGER NOT NULL UNIQUE,`
	`"Picture"	TEXT NOT NULL UNIQUE,`
	`"Savefile"	TEXT NOT NULL UNIQUE,`
	`PRIMARY KEY("Id" AUTOINCREMENT)`
`);`

`CREATE TABLE "Settings" (`
	`"Id"	INTEGER NOT NULL DEFAULT 1,`
	`"SoundCuesEnabled"	INTEGER NOT NULL DEFAULT 0,`
	`"HotkeysEnabled"	INTEGER NOT NULL DEFAULT 0,`
	`"SchedulerEnabled"	INTEGER NOT NULL DEFAULT 0,`
	`"BackupKey"	INTEGER NOT NULL DEFAULT 0,`
	`"RestoreKey"	INTEGER NOT NULL DEFAULT 0,`
	`"OverwriteKey"	INTEGER NOT NULL DEFAULT 0,`
	`"BackupModifier"	INTEGER NOT NULL DEFAULT 0,`
	`"RestoreModifier"	INTEGER NOT NULL DEFAULT 0,`
	`"OverwriteModifier"	INTEGER NOT NULL DEFAULT 0,`
	`"SchedulerInterval"	INTEGER NOT NULL DEFAULT 5,`
	`"SchedulerSkipType"	INTEGER NOT NULL DEFAULT 0,`
	`"SchedulerOverwriteType"	INTEGER NOT NULL DEFAULT 0`
`);`

`CREATE TRIGGER TR_Settings_BI`
`BEFORE INSERT`
`ON Settings`
`BEGIN`
`SELECT`
	`CASE`
		`WHEN (SELECT COUNT(*) FROM Settings) IS NOT NULL THEN`
			`RAISE (ABORT, 'Only one record allowed in Settings table')`
	`END;`
`END;`

`INSERT INTO Settings DEFAULT VALUES;`

`CREATE TRIGGER TR_Backup_AD`
`AFTER DELETE `
`ON Backup`
`BEGIN`
`DELETE FROM GoogleDrive WHERE BackupId = OLD.Id;`
`END;`

`CREATE TRIGGER TR_Backup_BI`
`BEFORE INSERT ON Backup`
`BEGIN`
`SELECT`
	`CASE`
		`WHEN (SELECT Id FROM Game WHERE IsCurrent = 1) IS NULL THEN`
			`RAISE (ABORT, 'No game is set as current')`
	`END;`
`END;`

`CREATE TRIGGER TR_Game_BD`
`BEFORE DELETE ON Game`
`BEGIN`
`DELETE FROM Backup WHERE GameId = OLD.Id;`
`END;`