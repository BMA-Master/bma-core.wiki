```sql
-- bmacdev."appMeta" definition

-- Drop table

-- DROP TABLE bmacdev."appMeta";

CREATE TABLE bmacdev."appMeta" (
	id bigserial NOT NULL,
	create_time timestamp DEFAULT now() NOT NULL,
	update_time timestamp NULL,
	status_time timestamp DEFAULT now() NOT NULL,
	"token" varchar NULL,
	"content" jsonb DEFAULT '[{"package":"", "style":"", "macro":"" }]'::json NULL,
	account int8 NULL,
	table_name varchar NULL,
	column_name varchar NULL,
	status varchar DEFAULT 'NEW'::character varying NOT NULL,
	CONSTRAINT "appMeta_pkey" PRIMARY KEY (id)
);
CREATE INDEX idx_appmeta_account ON bmacdev."appMeta" USING btree (account);
CREATE INDEX idx_appmeta_create_time ON bmacdev."appMeta" USING btree (create_time DESC);
CREATE INDEX idx_appmeta_status ON bmacdev."appMeta" USING btree (status);
CREATE INDEX idx_appmeta_table_column ON bmacdev."appMeta" USING btree (table_name, column_name);
CREATE INDEX idx_appmeta_token ON bmacdev."appMeta" USING btree (token);
CREATE INDEX idx_appmeta_update_time ON bmacdev."appMeta" USING btree (update_time DESC);


-- bmacdev."appSchema" definition

-- Drop table

-- DROP TABLE bmacdev."appSchema";

CREATE TABLE bmacdev."appSchema" (
	id bigserial NOT NULL, -- Sequence integer
	create_time timestamp DEFAULT now() NOT NULL, -- Timestamp of Row Inserted
	update_time timestamp DEFAULT now() NOT NULL, -- Timestamp of Row Updated
	table_name varchar NOT NULL, -- DB Table
	column_name varchar NOT NULL, -- DB Table Column Name
	"validate" jsonb NOT NULL, -- Schema JSON
	status varchar DEFAULT 'NEW'::character varying NOT NULL, -- Visibility State
	CONSTRAINT "appSchema_pkey" PRIMARY KEY (id)
);
CREATE INDEX idx_appschema_create_time ON bmacdev."appSchema" USING btree (create_time DESC);
CREATE INDEX idx_appschema_status ON bmacdev."appSchema" USING btree (status);
CREATE INDEX idx_appschema_table_column ON bmacdev."appSchema" USING btree (table_name, column_name);
CREATE INDEX idx_appschema_table_name ON bmacdev."appSchema" USING btree (table_name);
CREATE INDEX idx_appschema_update_time ON bmacdev."appSchema" USING btree (update_time DESC);

-- Column comments

COMMENT ON COLUMN bmacdev."appSchema".id IS 'Sequence integer';
COMMENT ON COLUMN bmacdev."appSchema".create_time IS 'Timestamp of Row Inserted';
COMMENT ON COLUMN bmacdev."appSchema".update_time IS 'Timestamp of Row Updated';
COMMENT ON COLUMN bmacdev."appSchema".table_name IS 'DB Table';
COMMENT ON COLUMN bmacdev."appSchema".column_name IS 'DB Table Column Name';
COMMENT ON COLUMN bmacdev."appSchema"."validate" IS 'Schema JSON';
COMMENT ON COLUMN bmacdev."appSchema".status IS 'Visibility State';


-- bmacdev."acctEntity" definition

-- Drop table

-- DROP TABLE bmacdev."acctEntity";

CREATE TABLE bmacdev."acctEntity" (
	id bigserial NOT NULL, -- Sequence integer
	create_time timestamp DEFAULT now() NOT NULL, -- Timestamp of Row Inserted
	update_time timestamp DEFAULT now() NOT NULL, -- Timestamp of Row Updated
	status_time timestamp DEFAULT now() NOT NULL, -- Timestamp of Last Status Change
	expire_time timestamp NULL, -- Timestamp of Entity End of Life Cycle
	signin_time timestamp NULL, -- Timestamp of Last Sign In
	create_by varchar NOT NULL, -- Created by Entity Primary Key
	modified_by varchar NOT NULL, -- Modified by Entity Primary Key
	parent varchar NULL, -- Parent Entity Primary Key
	email varchar NOT NULL, -- Email Address
	"first" varchar NOT NULL, -- First Name
	"last" varchar NOT NULL, -- Last Name
	phone varchar NULL, -- Phone Number
	company varchar NULL, -- Company Organisation
	webhooks jsonb DEFAULT '[{"uri":"", "event_criterion":"login", "method":"GET", "package": "?&" }]'::json NOT NULL, -- Webhook Callbacks Bumpdown JSON
	"resetHash" varchar NULL, -- Reset Hash toggle
	theme jsonb DEFAULT '{"brand":["EDBA08","915E00"], "primary":["92a8d1","364C75"], "secondary":["EDCED0","978284"],"lgo":"lgo.png"}'::json NOT NULL, -- Entity Theme JSON
	tags jsonb DEFAULT '[{"tag":"value"}]'::json NOT NULL, -- Tags Key Value Pairs JSON
	hash varchar NOT NULL, -- Secure Phrase
	"comments" jsonb DEFAULT '[{"initials":"","comment":"","date":""}]'::json NOT NULL, -- Comments Initialed Notes JSON
	"class" varchar DEFAULT 'client_standard_role'::character varying NOT NULL, -- Classification Taxonomy | Role
	status varchar DEFAULT 'NEW'::character varying NOT NULL, -- Visibility State
	guid varchar NOT NULL, -- Unique Number
	signout_time timestamp NULL, -- Timestamp of Last Sign Out
	CONSTRAINT fk_acctentity_create_by FOREIGN KEY (create_by) REFERENCES bmacdev."acctEntity"(guid) ON DELETE RESTRICT ON UPDATE CASCADE,
	CONSTRAINT fk_acctentity_modified_by FOREIGN KEY (modified_by) REFERENCES bmacdev."acctEntity"(guid) ON DELETE RESTRICT ON UPDATE CASCADE,
	CONSTRAINT fk_acctentity_parent FOREIGN KEY (parent) REFERENCES bmacdev."acctEntity"(guid) ON DELETE SET NULL ON UPDATE CASCADE
);
CREATE INDEX idx_acctentity_class ON bmacdev."acctEntity" USING btree (class);
CREATE INDEX idx_acctentity_create_by ON bmacdev."acctEntity" USING btree (create_by);
CREATE INDEX idx_acctentity_create_time ON bmacdev."acctEntity" USING btree (create_time DESC);
CREATE INDEX idx_acctentity_email ON bmacdev."acctEntity" USING btree (email);
CREATE UNIQUE INDEX idx_acctentity_guid ON bmacdev."acctEntity" USING btree (guid);
COMMENT ON INDEX bmacdev.idx_acctentity_guid IS 'Unique index on acctEntity GUID for fast lookups and referential integrity';
CREATE INDEX idx_acctentity_modified_by ON bmacdev."acctEntity" USING btree (modified_by);
CREATE INDEX idx_acctentity_parent ON bmacdev."acctEntity" USING btree (parent);
CREATE INDEX idx_acctentity_status ON bmacdev."acctEntity" USING btree (status);

-- Column comments

COMMENT ON COLUMN bmacdev."acctEntity".id IS 'Sequence integer';
COMMENT ON COLUMN bmacdev."acctEntity".create_time IS 'Timestamp of Row Inserted';
COMMENT ON COLUMN bmacdev."acctEntity".update_time IS 'Timestamp of Row Updated';
COMMENT ON COLUMN bmacdev."acctEntity".status_time IS 'Timestamp of Last Status Change';
COMMENT ON COLUMN bmacdev."acctEntity".expire_time IS 'Timestamp of Entity End of Life Cycle';
COMMENT ON COLUMN bmacdev."acctEntity".signin_time IS 'Timestamp of Last Sign In';
COMMENT ON COLUMN bmacdev."acctEntity".create_by IS 'Created by Entity Primary Key';
COMMENT ON COLUMN bmacdev."acctEntity".modified_by IS 'Modified by Entity Primary Key';
COMMENT ON COLUMN bmacdev."acctEntity".parent IS 'Parent Entity Primary Key';
COMMENT ON COLUMN bmacdev."acctEntity".email IS 'Email Address';
COMMENT ON COLUMN bmacdev."acctEntity"."first" IS 'First Name';
COMMENT ON COLUMN bmacdev."acctEntity"."last" IS 'Last Name';
COMMENT ON COLUMN bmacdev."acctEntity".phone IS 'Phone Number';
COMMENT ON COLUMN bmacdev."acctEntity".company IS 'Company Organisation';
COMMENT ON COLUMN bmacdev."acctEntity".webhooks IS 'Webhook Callbacks Bumpdown JSON';
COMMENT ON COLUMN bmacdev."acctEntity"."resetHash" IS 'Reset Hash toggle';
COMMENT ON COLUMN bmacdev."acctEntity".theme IS 'Entity Theme JSON';
COMMENT ON COLUMN bmacdev."acctEntity".tags IS 'Tags Key Value Pairs JSON';
COMMENT ON COLUMN bmacdev."acctEntity".hash IS 'Secure Phrase';
COMMENT ON COLUMN bmacdev."acctEntity"."comments" IS 'Comments Initialed Notes JSON';
COMMENT ON COLUMN bmacdev."acctEntity"."class" IS 'Classification Taxonomy | Role';
COMMENT ON COLUMN bmacdev."acctEntity".status IS 'Visibility State';
COMMENT ON COLUMN bmacdev."acctEntity".guid IS 'Unique Number';
COMMENT ON COLUMN bmacdev."acctEntity".signout_time IS 'Timestamp of Last Sign Out';

-- Foreign key comments

COMMENT ON CONSTRAINT fk_acctentity_create_by ON bmacdev."acctEntity" IS 'Creator must be a valid account entity GUID';
COMMENT ON CONSTRAINT fk_acctentity_modified_by ON bmacdev."acctEntity" IS 'Modifier must be a valid account entity GUID';
COMMENT ON CONSTRAINT fk_acctentity_parent ON bmacdev."acctEntity" IS 'Parent must be a valid account entity GUID';


-- bmacdev."appCorrespondence" definition

-- Drop table

-- DROP TABLE bmacdev."appCorrespondence";

CREATE TABLE bmacdev."appCorrespondence" (
	id bigserial NOT NULL, -- Sequence
	create_time timestamp DEFAULT now() NOT NULL,
	update_time timestamp DEFAULT now() NOT NULL,
	status_time timestamp DEFAULT now() NOT NULL,
	create_by varchar NOT NULL,
	modified_by varchar NOT NULL,
	email_from varchar NULL,
	email_to varchar NULL,
	email_subject varchar NULL,
	email_body varchar NULL,
	sms_to varchar NULL,
	"first" varchar NULL,
	"last" varchar NULL,
	links jsonb DEFAULT '[{"Click Here":""}]'::json NULL,
	theme jsonb DEFAULT '{"brand":["EDBA08","915E00"], "primary":["92a8d1","364C75"], "secondary":["EDCED0","978284"],"lgo":"lgo.png"}'::json NULL,
	tags jsonb DEFAULT '[{"tag":""}]'::json NULL,
	"class" varchar DEFAULT 'email'::character varying NOT NULL,
	status varchar DEFAULT 'NEW'::character varying NOT NULL,
	guid varchar NOT NULL,
	CONSTRAINT "appCorrespondence_pkey" PRIMARY KEY (id),
	CONSTRAINT fk_appcorrespondence_create_by FOREIGN KEY (create_by) REFERENCES bmacdev."acctEntity"(guid) ON DELETE RESTRICT ON UPDATE CASCADE,
	CONSTRAINT fk_appcorrespondence_modified_by FOREIGN KEY (modified_by) REFERENCES bmacdev."acctEntity"(guid) ON DELETE RESTRICT ON UPDATE CASCADE
);
CREATE INDEX idx_appcorrespondence_class ON bmacdev."appCorrespondence" USING btree (class);
CREATE INDEX idx_appcorrespondence_create_by ON bmacdev."appCorrespondence" USING btree (create_by);
CREATE INDEX idx_appcorrespondence_create_time ON bmacdev."appCorrespondence" USING btree (create_time DESC);
CREATE INDEX idx_appcorrespondence_email_from ON bmacdev."appCorrespondence" USING btree (email_from);
CREATE INDEX idx_appcorrespondence_email_to ON bmacdev."appCorrespondence" USING btree (email_to);
CREATE UNIQUE INDEX idx_appcorrespondence_guid ON bmacdev."appCorrespondence" USING btree (guid);
COMMENT ON INDEX bmacdev.idx_appcorrespondence_guid IS 'Unique index on appCorrespondence GUID for fast lookups';
CREATE INDEX idx_appcorrespondence_modified_by ON bmacdev."appCorrespondence" USING btree (modified_by);
CREATE INDEX idx_appcorrespondence_status ON bmacdev."appCorrespondence" USING btree (status);

-- Column comments

COMMENT ON COLUMN bmacdev."appCorrespondence".id IS 'Sequence';

-- Foreign key comments

COMMENT ON CONSTRAINT fk_appcorrespondence_create_by ON bmacdev."appCorrespondence" IS 'Creator must be a valid account entity GUID';
COMMENT ON CONSTRAINT fk_appcorrespondence_modified_by ON bmacdev."appCorrespondence" IS 'Modifier must be a valid account entity GUID';


-- bmacdev."appMeter" definition

-- Drop table

-- DROP TABLE bmacdev."appMeter";

CREATE TABLE bmacdev."appMeter" (
	id serial4 NOT NULL,
	create_time timestamp DEFAULT now() NOT NULL,
	"acctEntity" varchar NOT NULL,
	ip varchar NULL,
	uri varchar NULL,
	"token" varchar NULL,
	caption varchar NULL,
	"content" jsonb NULL,
	status varchar DEFAULT 'NEW'::character varying NOT NULL,
	CONSTRAINT "appMeter_pkey" PRIMARY KEY (id),
	CONSTRAINT fk_appmeter_acctentity FOREIGN KEY ("acctEntity") REFERENCES bmacdev."acctEntity"(guid) ON DELETE RESTRICT ON UPDATE CASCADE
);
CREATE INDEX idx_appmeter_acctentity ON bmacdev."appMeter" USING btree ("acctEntity");
CREATE INDEX idx_appmeter_acctentity_status ON bmacdev."appMeter" USING btree ("acctEntity", status);
CREATE INDEX idx_appmeter_create_time ON bmacdev."appMeter" USING btree (create_time DESC);
CREATE INDEX idx_appmeter_ip ON bmacdev."appMeter" USING btree (ip);
CREATE INDEX idx_appmeter_status ON bmacdev."appMeter" USING btree (status);
CREATE INDEX idx_appmeter_uri ON bmacdev."appMeter" USING btree (uri);

-- Foreign key comments

COMMENT ON CONSTRAINT fk_appmeter_acctentity ON bmacdev."appMeter" IS 'Account entity reference must be a valid GUID';
```