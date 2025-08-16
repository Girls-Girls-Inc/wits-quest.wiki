```-- WARNING: This schema is for context only and is not meant to be run.
-- Table order and constraints may not be valid for execution.

CREATE TABLE public.collectibles (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  createdAt timestamp with time zone NOT NULL DEFAULT now(),
  name text,
  description text,
  imageUrl text,
  CONSTRAINT collectibles_pkey PRIMARY KEY (id)
);
CREATE TABLE public.leaderboard (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  userId uuid,
  periodType timestamp with time zone NOT NULL,
  periodStart timestamp without time zone,
  periodEnd timestamp without time zone,
  points bigint,
  rank bigint,
  CONSTRAINT leaderboard_pkey PRIMARY KEY (id),
  CONSTRAINT leaderboard_userId_fkey FOREIGN KEY (userId) REFERENCES auth.users(id)
);
CREATE TABLE public.locations (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  name text NOT NULL,
  latitude double precision,
  longitude double precision,
  radius double precision,
  CONSTRAINT locations_pkey PRIMARY KEY (id)
);
CREATE TABLE public.quests (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  createdAt timestamp with time zone NOT NULL DEFAULT now(),
  name text NOT NULL,
  description text,
  imageUrl text,
  type text,
  collectibleId bigint,
  createdBy uuid,
  locationId bigint,
  step ARRAY,
  clueText text,
  pointsAchievable bigint,
  isActive boolean,
  question text,
  answer text,
  CONSTRAINT quests_pkey PRIMARY KEY (id),
  CONSTRAINT quests_collectibleId_fkey FOREIGN KEY (collectibleId) REFERENCES public.collectibles(id),
  CONSTRAINT quests_createdBy_fkey FOREIGN KEY (createdBy) REFERENCES auth.users(id),
  CONSTRAINT quests_locationId_fkey FOREIGN KEY (locationId) REFERENCES public.locations(id)
);
CREATE TABLE public.userInventory (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  userId uuid NOT NULL,
  collectibleId bigint NOT NULL,
  earnedAt timestamp with time zone NOT NULL,
  CONSTRAINT userInventory_pkey PRIMARY KEY (id),
  CONSTRAINT userInventory_collectibleId_fkey FOREIGN KEY (collectibleId) REFERENCES public.collectibles(id),
  CONSTRAINT userInventory_userId_fkey FOREIGN KEY (userId) REFERENCES auth.users(id)
);
CREATE TABLE public.userQuests (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  userId uuid,
  questId bigint,
  step text,
  isComplete boolean,
  completedAt timestamp without time zone,
  CONSTRAINT userQuests_pkey PRIMARY KEY (id),
  CONSTRAINT userQuests_questId_fkey FOREIGN KEY (questId) REFERENCES public.quests(id),
  CONSTRAINT userQuests_userId_fkey FOREIGN KEY (userId) REFERENCES auth.users(id)
);
```