![Database Schema](https://github.com/edenspring/Finder-tinder-for-dnd-/blob/main/Finder.rev2.png)


```CREATE TABLE "players" (
  "id" SERIAL PRIMARY KEY,
  "user_name" varchar,
  "email" varchar,
  "hashed_password" varchar,
  "user_photo" varchar,
  "about_me" text
);

CREATE TABLE "groups" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "name" varchar,
  "ruleset" varchar,
  "recruiting" boolean
);

CREATE TABLE "characters" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "name" varchar,
  "class" varchar,
  "bio" text,
  "character_sheet" varchar
);

CREATE TABLE "chats" (
  "id" SERIAL PRIMARY KEY,
  "name" varchar
);

CREATE TABLE "chat_members" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "group_id" int,
  "chat_id" int
);

CREATE TABLE "messages" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "group_id" int,
  "chat_id" int,
  "content" text
);

CREATE TABLE "group_members" (
  "group_id" int,
  "player_id_id" int,
  "character_id" int,
  "user_status" int
);

CREATE TABLE "blocks" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "group_id" int
);

CREATE TABLE "matches" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "group_id" int,
  "matched_status" int NOT NULL
);

CREATE TABLE "tags" (
  "id" SERIAL PRIMARY KEY,
  "player_id" int,
  "group_id" int,
  "tag_text" varchar
);

ALTER TABLE "groups" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "characters" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "chat_members" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "chat_members" ADD FOREIGN KEY ("group_id") REFERENCES "groups" ("id");

ALTER TABLE "chat_members" ADD FOREIGN KEY ("chat_id") REFERENCES "chats" ("id");

ALTER TABLE "messages" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "messages" ADD FOREIGN KEY ("group_id") REFERENCES "players" ("id");

ALTER TABLE "messages" ADD FOREIGN KEY ("chat_id") REFERENCES "chats" ("id");

ALTER TABLE "group_members" ADD FOREIGN KEY ("group_id") REFERENCES "groups" ("id");

ALTER TABLE "group_members" ADD FOREIGN KEY ("player_id_id") REFERENCES "players" ("id");

ALTER TABLE "group_members" ADD FOREIGN KEY ("character_id") REFERENCES "characters" ("id");

ALTER TABLE "blocks" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "blocks" ADD FOREIGN KEY ("group_id") REFERENCES "groups" ("id");

ALTER TABLE "matches" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "matches" ADD FOREIGN KEY ("group_id") REFERENCES "groups" ("id");

ALTER TABLE "tags" ADD FOREIGN KEY ("player_id") REFERENCES "players" ("id");

ALTER TABLE "tags" ADD FOREIGN KEY ("group_id") REFERENCES "groups" ("id");
```