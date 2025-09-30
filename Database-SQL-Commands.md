```-- WARNING: This schema is for context only and is not meant to be run.
-- Table order and constraints may not be valid for execution.

CREATE TABLE public.backup_private_leaderboard_members (
  id uuid,
  leaderboardId uuid,
  userId uuid,
  role text,
  joinedAt timestamp with time zone
);
CREATE TABLE public.backup_private_leaderboards (
  id uuid,
  ownerUserId uuid,
  name text,
  inviteCode text,
  description text,
  coverImage text,
  periodType text,
  periodStart timestamp with time zone,
  periodEnd timestamp with time zone,
  isActive boolean,
  createdAt timestamp with time zone
);
CREATE TABLE public.collectibles (
  id bigint NOT NULL,
  createdAt timestamp with time zone NOT NULL DEFAULT now(),
  name text,
  description text,
  imageUrl text,
  CONSTRAINT collectibles_pkey PRIMARY KEY (id)
);
CREATE TABLE public.hunts (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT now(),
  name text,
  description text,
  question text,
  answer text,
  timeLimit bigint,
  CONSTRAINT hunts_pkey PRIMARY KEY (id)
);
CREATE TABLE public.leaderboard (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  userId uuid NOT NULL,
  periodType text NOT NULL,
  periodStart timestamp without time zone,
  periodEnd timestamp without time zone,
  points bigint,
  CONSTRAINT leaderboard_pkey PRIMARY KEY (userId, id),
  CONSTRAINT leaderboard_userId_fkey FOREIGN KEY (userId) REFERENCES auth.users(id),
  CONSTRAINT fk_leaderboard_userdata FOREIGN KEY (userId) REFERENCES public.userData(userId)
);
CREATE TABLE public.locations (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  name text NOT NULL,
  latitude double precision,
  longitude double precision,
  radius double precision,
  CONSTRAINT locations_pkey PRIMARY KEY (id)
);
CREATE TABLE public.private_leaderboard_members (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  leaderboardId uuid NOT NULL,
  userId uuid NOT NULL,
  role text NOT NULL DEFAULT '''member'''::text,
  joinedAt timestamp with time zone NOT NULL DEFAULT now(),
  CONSTRAINT private_leaderboard_members_pkey PRIMARY KEY (id),
  CONSTRAINT private_leaderboard_members_leaderboard_id_fkey FOREIGN KEY (leaderboardId) REFERENCES public.private_leaderboards(id),
  CONSTRAINT private_leaderboard_members_user_id_fkey FOREIGN KEY (userId) REFERENCES auth.users(id)
);
CREATE TABLE public.private_leaderboards (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  ownerUserId uuid NOT NULL,
  name text NOT NULL,
  inviteCode text NOT NULL DEFAULT "substring"(md5((gen_random_uuid())::text), 1, 8) UNIQUE,
  description text,
  coverImage text,
  periodType text,
  periodStart timestamp with time zone,
  periodEnd timestamp with time zone,
  isActive boolean,
  createdAt timestamp with time zone,
  CONSTRAINT private_leaderboards_pkey PRIMARY KEY (id),
  CONSTRAINT private_leaderboards_ownerUserId_fkey FOREIGN KEY (ownerUserId) REFERENCES auth.users(id)
);
CREATE TABLE public.quests (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  createdAt timestamp with time zone NOT NULL DEFAULT (now() AT TIME ZONE 'utc'::text),
  name text NOT NULL,
  description text,
  collectibleId bigint,
  createdBy uuid,
  locationId bigint,
  pointsAchievable bigint,
  isActive boolean,
  huntId bigint DEFAULT '1'::bigint,
  quizId integer,
  CONSTRAINT quests_pkey PRIMARY KEY (id),
  CONSTRAINT quests_locationId_fkey FOREIGN KEY (locationId) REFERENCES public.locations(id),
  CONSTRAINT quests_collectibleId_fkey FOREIGN KEY (collectibleId) REFERENCES public.collectibles(id),
  CONSTRAINT quests_createdBy_fkey FOREIGN KEY (createdBy) REFERENCES auth.users(id),
  CONSTRAINT quests_huntId_fkey FOREIGN KEY (huntId) REFERENCES public.hunts(id),
  CONSTRAINT quests_quizId_fkey FOREIGN KEY (quizId) REFERENCES public.quizzes(id)
);
CREATE TABLE public.quizzes (
  id integer NOT NULL DEFAULT nextval('quiz_id_seq'::regclass),
  questionText text NOT NULL,
  questionType text NOT NULL CHECK ("questionType" = ANY (ARRAY['mcq'::text, 'text'::text])),
  options jsonb,
  correctAnswer text NOT NULL,
  CONSTRAINT quizzes_pkey PRIMARY KEY (id)
);
CREATE TABLE public.userData (
  created_at timestamp with time zone NOT NULL DEFAULT now(),
  isModerator boolean,
  email text,
  userId uuid NOT NULL,
  CONSTRAINT userData_pkey PRIMARY KEY (userId),
  CONSTRAINT userData_userId_fkey FOREIGN KEY (userId) REFERENCES auth.users(id),
  CONSTRAINT fk_userdata_authuser FOREIGN KEY (userId) REFERENCES auth.users(id)
);
CREATE TABLE public.userHunts (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  userId uuid,
  huntId bigint,
  startedAt timestamp with time zone,
  timeLimit integer,
  isComplete boolean NOT NULL DEFAULT false,
  completedAt timestamp with time zone,
  isActive boolean DEFAULT false,
  closingAt timestamp with time zone,
  CONSTRAINT userHunts_pkey PRIMARY KEY (id),
  CONSTRAINT userHunts_huntId_fkey FOREIGN KEY (huntId) REFERENCES public.hunts(id),
  CONSTRAINT userHunts_userId_fkey FOREIGN KEY (userId) REFERENCES auth.users(id)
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