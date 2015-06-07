Welcome to the Health-Tracker-Website wiki!
SQL: 

CREATE SEQUENCE activity_id_sequence
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


SET default_with_oids = false;

--
-- TOC entry 171 (class 1259 OID 73731)
-- Name: activity; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE activity (
    "activityID" integer DEFAULT nextval('activity_id_sequence'::regclass) NOT NULL,
    username character varying,
    date date
);


--
-- TOC entry 2090 (class 0 OID 0)
-- Dependencies: 171
-- Name: TABLE activity; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE activity IS 'Represents activities a user registers.';


--
-- TOC entry 2091 (class 0 OID 0)
-- Dependencies: 171
-- Name: COLUMN activity."activityID"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN activity."activityID" IS 'The ID of the activty';


--
-- TOC entry 2092 (class 0 OID 0)
-- Dependencies: 171
-- Name: COLUMN activity.username; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN activity.username IS 'The username of the user registering the activity.';


--
-- TOC entry 2093 (class 0 OID 0)
-- Dependencies: 171
-- Name: COLUMN activity.date; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN activity.date IS 'The date the activity was registered.';


--
-- TOC entry 172 (class 1259 OID 73738)
-- Name: exercise_session; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE exercise_session (
    "activityID" integer NOT NULL,
    "exerciseID" integer NOT NULL,
    duration integer,
    distance double precision
);


--
-- TOC entry 2094 (class 0 OID 0)
-- Dependencies: 172
-- Name: TABLE exercise_session; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE exercise_session IS 'An exercise activity.';


--
-- TOC entry 2095 (class 0 OID 0)
-- Dependencies: 172
-- Name: COLUMN exercise_session."activityID"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_session."activityID" IS 'Every exercise maps to an entry in the activity table (to model inheritance)';


--
-- TOC entry 2096 (class 0 OID 0)
-- Dependencies: 172
-- Name: COLUMN exercise_session."exerciseID"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_session."exerciseID" IS 'The type of exercise this session handled.';


--
-- TOC entry 2097 (class 0 OID 0)
-- Dependencies: 172
-- Name: COLUMN exercise_session.duration; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_session.duration IS 'The duration of the exercise in minutes.';


--
-- TOC entry 2098 (class 0 OID 0)
-- Dependencies: 172
-- Name: COLUMN exercise_session.distance; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_session.distance IS 'The distance of the exercise in (TBD)';


--
-- TOC entry 173 (class 1259 OID 73741)
-- Name: exercise_type_exerciseID_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE "exercise_type_exerciseID_seq"
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 174 (class 1259 OID 73743)
-- Name: exercise_type_name_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE exercise_type_name_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 175 (class 1259 OID 73745)
-- Name: exercise_type; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE exercise_type (
    "exerciseID" integer DEFAULT nextval('"exercise_type_exerciseID_seq"'::regclass) NOT NULL,
    name character varying DEFAULT nextval('exercise_type_name_seq'::regclass) NOT NULL,
    "caloriesPerMinute" double precision NOT NULL
);


--
-- TOC entry 2099 (class 0 OID 0)
-- Dependencies: 175
-- Name: TABLE exercise_type; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE exercise_type IS 'Contains the exercise a user can perform.';


--
-- TOC entry 2100 (class 0 OID 0)
-- Dependencies: 175
-- Name: COLUMN exercise_type."exerciseID"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_type."exerciseID" IS 'The unique id of the exercise.';


--
-- TOC entry 2101 (class 0 OID 0)
-- Dependencies: 175
-- Name: COLUMN exercise_type.name; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_type.name IS 'Name of the exercise.';


--
-- TOC entry 2102 (class 0 OID 0)
-- Dependencies: 175
-- Name: COLUMN exercise_type."caloriesPerMinute"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN exercise_type."caloriesPerMinute" IS 'Calories the exercise burns per minute.';


--
-- TOC entry 176 (class 1259 OID 73753)
-- Name: goal_goal_id_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE goal_goal_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 177 (class 1259 OID 73755)
-- Name: goal; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE goal (
    goal_id integer DEFAULT nextval('goal_goal_id_seq'::regclass) NOT NULL,
    user_name character varying NOT NULL,
    description character varying,
    target_weight double precision NOT NULL,
    target_date date,
    group_name character varying,
    status character varying DEFAULT 'ACTIVE'::character varying NOT NULL,
    type character varying
);


--
-- TOC entry 2103 (class 0 OID 0)
-- Dependencies: 177
-- Name: TABLE goal; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE goal IS 'Goals created by users';


--
-- TOC entry 2104 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.goal_id; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.goal_id IS 'primary key of goal';


--
-- TOC entry 2105 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.user_name; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.user_name IS 'User who owns this goal';


--
-- TOC entry 2106 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.description; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.description IS 'Description of the goal';


--
-- TOC entry 2107 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.target_weight; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.target_weight IS 'The target weight this goal is aiming for';


--
-- TOC entry 2108 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.target_date; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.target_date IS 'The target date to reach this goal by';


--
-- TOC entry 2109 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.group_name; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.group_name IS 'The group this goal maps to';


--
-- TOC entry 2110 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.status; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.status IS 'The status of the goal, either ACTIVE, SUCCESSFUL, or EXPIRED';


--
-- TOC entry 2111 (class 0 OID 0)
-- Dependencies: 177
-- Name: COLUMN goal.type; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN goal.type IS 'Either a Gain or Loss type of weight target';


--
-- TOC entry 178 (class 1259 OID 73763)
-- Name: group_membership_membership_id_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE group_membership_membership_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 179 (class 1259 OID 73765)
-- Name: group_membership; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE group_membership (
    membership_id integer DEFAULT nextval('group_membership_membership_id_seq'::regclass) NOT NULL,
    group_name character varying NOT NULL,
    user_name character varying NOT NULL
);


--
-- TOC entry 2112 (class 0 OID 0)
-- Dependencies: 179
-- Name: TABLE group_membership; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE group_membership IS 'Memberships associated between users and groups.';


--
-- TOC entry 180 (class 1259 OID 73772)
-- Name: groups; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE groups (
    group_name character varying NOT NULL,
    admin_user character varying NOT NULL
);


--
-- TOC entry 2113 (class 0 OID 0)
-- Dependencies: 180
-- Name: TABLE groups; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE groups IS 'User groups';


--
-- TOC entry 2114 (class 0 OID 0)
-- Dependencies: 180
-- Name: COLUMN groups.group_name; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN groups.group_name IS 'The name of the group, each is unique.';


--
-- TOC entry 2115 (class 0 OID 0)
-- Dependencies: 180
-- Name: COLUMN groups.admin_user; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN groups.admin_user IS 'The user who has admin privileges for this group';


--
-- TOC entry 181 (class 1259 OID 73778)
-- Name: meal_sustenance_id_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE meal_sustenance_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 182 (class 1259 OID 73780)
-- Name: meal_sustenance; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE meal_sustenance (
    "meal_sustenance_ID" integer NOT NULL,
    sustenance_id integer NOT NULL,
    id integer DEFAULT nextval('meal_sustenance_id_seq'::regclass) NOT NULL,
    calories_consumed double precision DEFAULT 0 NOT NULL
);


--
-- TOC entry 2116 (class 0 OID 0)
-- Dependencies: 182
-- Name: TABLE meal_sustenance; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE meal_sustenance IS 'links registered meal and sustenance';


--
-- TOC entry 2117 (class 0 OID 0)
-- Dependencies: 182
-- Name: COLUMN meal_sustenance.calories_consumed; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN meal_sustenance.calories_consumed IS 'The calories of this sustenance consumed';


--
-- TOC entry 183 (class 1259 OID 73785)
-- Name: past_goal; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE past_goal (
    goal_history_id integer NOT NULL,
    goal_id integer,
    user_name character varying,
    description character varying,
    target_weight double precision,
    target_date date,
    group_name character varying
);


--
-- TOC entry 184 (class 1259 OID 73791)
-- Name: past_goal_goal_history_id_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE past_goal_goal_history_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 2118 (class 0 OID 0)
-- Dependencies: 184
-- Name: past_goal_goal_history_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: -
--

ALTER SEQUENCE past_goal_goal_history_id_seq OWNED BY past_goal.goal_history_id;


--
-- TOC entry 185 (class 1259 OID 73793)
-- Name: past_weight; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE past_weight (
    weight_history_id integer NOT NULL,
    user_name character varying NOT NULL,
    recorded_weight double precision NOT NULL,
    date_recorded date NOT NULL
);


--
-- TOC entry 186 (class 1259 OID 73799)
-- Name: registered meal - meal_sustenance_ID incrementer; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE "registered meal - meal_sustenance_ID incrementer"
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 187 (class 1259 OID 73801)
-- Name: registered_meal; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE registered_meal (
    "activityID" integer NOT NULL,
    "meal_sustenance_ID" integer DEFAULT nextval('"registered meal - meal_sustenance_ID incrementer"'::regclass) NOT NULL,
    type character varying NOT NULL
);


--
-- TOC entry 2119 (class 0 OID 0)
-- Dependencies: 187
-- Name: TABLE registered_meal; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE registered_meal IS 'A register meal activity.';


--
-- TOC entry 2120 (class 0 OID 0)
-- Dependencies: 187
-- Name: COLUMN registered_meal."activityID"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN registered_meal."activityID" IS 'Maps to an entry in the activity table (to model inheritance)';


--
-- TOC entry 2121 (class 0 OID 0)
-- Dependencies: 187
-- Name: COLUMN registered_meal."meal_sustenance_ID"; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN registered_meal."meal_sustenance_ID" IS 'The food and drink contained in this meal.';


--
-- TOC entry 2122 (class 0 OID 0)
-- Dependencies: 187
-- Name: COLUMN registered_meal.type; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN registered_meal.type IS 'The type of meal this was (ie. Breakfast, Dinner, etc)';


--
-- TOC entry 188 (class 1259 OID 73808)
-- Name: sustenance_sustenance_id_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE sustenance_sustenance_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 189 (class 1259 OID 73810)
-- Name: sustenance; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE sustenance (
    sustenance_id integer DEFAULT nextval('sustenance_sustenance_id_seq'::regclass) NOT NULL,
    name character varying NOT NULL,
    created_by character varying DEFAULT 'SYSTEM'::character varying
);


--
-- TOC entry 2123 (class 0 OID 0)
-- Dependencies: 189
-- Name: TABLE sustenance; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE sustenance IS 'Records information about food and drink items';


--
-- TOC entry 2124 (class 0 OID 0)
-- Dependencies: 189
-- Name: COLUMN sustenance.created_by; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON COLUMN sustenance.created_by IS 'The user who created this sustenance';


--
-- TOC entry 190 (class 1259 OID 73818)
-- Name: users; Type: TABLE; Schema: public; Owner: -
--

CREATE TABLE users (
    user_name character varying(20) NOT NULL,
    password character varying(20) NOT NULL,
    "firstName" character varying(30) DEFAULT NULL::character varying,
    "lastName" character varying(30) DEFAULT NULL::character varying,
    email character varying(30) DEFAULT NULL::character varying,
    weight double precision DEFAULT (-1),
    height double precision DEFAULT (-1),
    age integer,
    "activeLevel" character varying,
    gender character varying
);


--
-- TOC entry 2125 (class 0 OID 0)
-- Dependencies: 190
-- Name: TABLE users; Type: COMMENT; Schema: public; Owner: -
--

COMMENT ON TABLE users IS 'Stores the users of the database';


--
-- TOC entry 191 (class 1259 OID 73826)
-- Name: weight_history_weight_history_id_seq; Type: SEQUENCE; Schema: public; Owner: -
--

CREATE SEQUENCE weight_history_weight_history_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


--
-- TOC entry 2126 (class 0 OID 0)
-- Dependencies: 191
-- Name: weight_history_weight_history_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: -
--

ALTER SEQUENCE weight_history_weight_history_id_seq OWNED BY past_weight.weight_history_id;


--
-- TOC entry 1903 (class 2604 OID 73828)
-- Name: goal_history_id; Type: DEFAULT; Schema: public; Owner: -
--

ALTER TABLE ONLY past_goal ALTER COLUMN goal_history_id SET DEFAULT nextval('past_goal_goal_history_id_seq'::regclass);


--
-- TOC entry 1904 (class 2604 OID 73829)
-- Name: weight_history_id; Type: DEFAULT; Schema: public; Owner: -
--

ALTER TABLE ONLY past_weight ALTER COLUMN weight_history_id SET DEFAULT nextval('weight_history_weight_history_id_seq'::regclass);


--
-- TOC entry 2062 (class 0 OID 73731)
-- Dependencies: 171
-- Data for Name: activity; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO activity VALUES (1, 'test1', '2015-03-07');
INSERT INTO activity VALUES (15, 'test1', '2299-09-09');
INSERT INTO activity VALUES (16, 'test2', '2299-09-09');
INSERT INTO activity VALUES (30, 'test1', '2015-04-15');
INSERT INTO activity VALUES (31, 'test1', '2015-04-15');
INSERT INTO activity VALUES (32, 'test1', '2015-04-15');
INSERT INTO activity VALUES (33, 'test1', '2015-04-15');
INSERT INTO activity VALUES (34, 'test1', '2015-03-15');
INSERT INTO activity VALUES (35, 'test1', '2015-03-15');
INSERT INTO activity VALUES (36, 'test1', '2015-03-15');


--
-- TOC entry 2127 (class 0 OID 0)
-- Dependencies: 170
-- Name: activity_id_sequence; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('activity_id_sequence', 36, true);


--
-- TOC entry 2063 (class 0 OID 73738)
-- Dependencies: 172
-- Data for Name: exercise_session; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO exercise_session VALUES (1, 1, 60, NULL);
INSERT INTO exercise_session VALUES (15, 1, 200, 0);
INSERT INTO exercise_session VALUES (16, 2, 60, 0);


--
-- TOC entry 2066 (class 0 OID 73745)
-- Dependencies: 175
-- Data for Name: exercise_type; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO exercise_type VALUES (1, 'Jogging', 3.5);
INSERT INTO exercise_type VALUES (2, 'Skipping', 4);


--
-- TOC entry 2128 (class 0 OID 0)
-- Dependencies: 173
-- Name: exercise_type_exerciseID_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('"exercise_type_exerciseID_seq"', 2, true);


--
-- TOC entry 2129 (class 0 OID 0)
-- Dependencies: 174
-- Name: exercise_type_name_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('exercise_type_name_seq', 1, false);


--
-- TOC entry 2068 (class 0 OID 73755)
-- Dependencies: 177
-- Data for Name: goal; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO goal VALUES (19, 'test2', 'this is a test group goal', 150, '2015-04-07', 'Monster - Unleash the Beast', 'SUCCESSFUL', 'LOSS');
INSERT INTO goal VALUES (16, 'test2', '2015/04/08 group', 144, '2015-04-07', 'Monster - Unleash the Beast', 'SUCCESSFUL', 'GAIN');
INSERT INTO goal VALUES (20, 'test1', 'testing', 60, '2015-04-12', NULL, 'EXPIRED', 'LOSS');
INSERT INTO goal VALUES (8, 'test1', 'I wanna test', 111, '2015-03-24', NULL, 'EXPIRED', 'GAIN');
INSERT INTO goal VALUES (12, 'test1', 'testing expired goals', 100, '2014-02-20', NULL, 'EXPIRED', 'GAIN');
INSERT INTO goal VALUES (13, 'test1', 'adam checking', 222, '2014-02-20', NULL, 'EXPIRED', 'GAIN');
INSERT INTO goal VALUES (17, 'test1', '2015/04/08 group', 144, '2015-04-07', 'Monster - Unleash the Beast', 'EXPIRED', 'GAIN');
INSERT INTO goal VALUES (9, 'test1', 'testing description edit', 211, '2015-03-29', NULL, 'SUCCESSFUL', 'LOSS');
INSERT INTO goal VALUES (11, 'test1', 'This is a test goal', 101, '2015-03-29', NULL, 'SUCCESSFUL', 'LOSS');
INSERT INTO goal VALUES (14, 'test1', 'Testing notifications', 142, '2015-04-10', NULL, 'SUCCESSFUL', 'LOSS');
INSERT INTO goal VALUES (15, 'test1', 'This is a test group goal', 144, '2015-04-07', 'Monster - Unleash the Beast', 'SUCCESSFUL', 'LOSS');
INSERT INTO goal VALUES (18, 'test1', '2015/04/08 group', 144, '2015-04-07', 'Monster - Unleash the Beast', 'SUCCESSFUL', 'LOSS');
INSERT INTO goal VALUES (10, 'test1', 'asdasdsa', 40, '2015-03-24', NULL, 'SUCCESSFUL', 'GAIN');


--
-- TOC entry 2130 (class 0 OID 0)
-- Dependencies: 176
-- Name: goal_goal_id_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('goal_goal_id_seq', 20, true);


--
-- TOC entry 2070 (class 0 OID 73765)
-- Dependencies: 179
-- Data for Name: group_membership; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO group_membership VALUES (14, 'Red Bull - Gives You Wings', 'test2');
INSERT INTO group_membership VALUES (24, 'Monster - Unleash the Beast', 'test2');
INSERT INTO group_membership VALUES (25, 'Monster - Unleash the Beast', 'test1');
INSERT INTO group_membership VALUES (26, 'Red Bull - Gives You Wings', 'test1');


--
-- TOC entry 2131 (class 0 OID 0)
-- Dependencies: 178
-- Name: group_membership_membership_id_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('group_membership_membership_id_seq', 26, true);


--
-- TOC entry 2071 (class 0 OID 73772)
-- Dependencies: 180
-- Data for Name: groups; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO groups VALUES ('Monster - Unleash the Beast', 'test1');
INSERT INTO groups VALUES ('Red Bull - Gives You Wings', 'test1');


--
-- TOC entry 2073 (class 0 OID 73780)
-- Dependencies: 182
-- Data for Name: meal_sustenance; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO meal_sustenance VALUES (14, 1, 9, 0);
INSERT INTO meal_sustenance VALUES (15, 1, 10, 0);
INSERT INTO meal_sustenance VALUES (16, 1, 11, 0);
INSERT INTO meal_sustenance VALUES (17, 1, 12, 0);
INSERT INTO meal_sustenance VALUES (18, 1, 13, 0);
INSERT INTO meal_sustenance VALUES (17, 1, 14, 100);
INSERT INTO meal_sustenance VALUES (19, 1, 15, 122);
INSERT INTO meal_sustenance VALUES (18, 1, 16, 1123);
INSERT INTO meal_sustenance VALUES (20, 4, 17, 100000);


--
-- TOC entry 2132 (class 0 OID 0)
-- Dependencies: 181
-- Name: meal_sustenance_id_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('meal_sustenance_id_seq', 17, true);


--
-- TOC entry 2074 (class 0 OID 73785)
-- Dependencies: 183
-- Data for Name: past_goal; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO past_goal VALUES (1, 20, 'test1', 'testing', 150, '2015-04-15', 'null');
INSERT INTO past_goal VALUES (2, 20, 'test1', 'testing', 155, '2015-04-15', '');
INSERT INTO past_goal VALUES (3, 20, 'test1', 'testing', 165, '2015-04-15', '');
INSERT INTO past_goal VALUES (4, 20, 'test1', 'testing', 165, '2015-04-15', '');
INSERT INTO past_goal VALUES (5, 20, 'test1', 'testing', 165, '2015-04-15', '');
INSERT INTO past_goal VALUES (6, 20, 'test1', 'testing', 60, '2015-04-15', '');


--
-- TOC entry 2133 (class 0 OID 0)
-- Dependencies: 184
-- Name: past_goal_goal_history_id_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('past_goal_goal_history_id_seq', 6, true);


--
-- TOC entry 2076 (class 0 OID 73793)
-- Dependencies: 185
-- Data for Name: past_weight; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO past_weight VALUES (1, 'test1', 70.299999999999997, '2015-04-13');
INSERT INTO past_weight VALUES (4, 'test1', 80, '2015-03-13');
INSERT INTO past_weight VALUES (5, 'test1', 90, '2015-02-13');
INSERT INTO past_weight VALUES (6, 'test1', 50, '2015-01-13');


--
-- TOC entry 2134 (class 0 OID 0)
-- Dependencies: 186
-- Name: registered meal - meal_sustenance_ID incrementer; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('"registered meal - meal_sustenance_ID incrementer"', 20, true);


--
-- TOC entry 2078 (class 0 OID 73801)
-- Dependencies: 187
-- Data for Name: registered_meal; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO registered_meal VALUES (30, 14, 'lunch');
INSERT INTO registered_meal VALUES (31, 15, 'dinner');
INSERT INTO registered_meal VALUES (32, 16, 'snacks');
INSERT INTO registered_meal VALUES (33, 17, 'breakfast');
INSERT INTO registered_meal VALUES (34, 18, 'breakfast');
INSERT INTO registered_meal VALUES (35, 19, 'lunch');
INSERT INTO registered_meal VALUES (36, 20, 'dinner');


--
-- TOC entry 2080 (class 0 OID 73810)
-- Dependencies: 189
-- Data for Name: sustenance; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO sustenance VALUES (1, 'Peanuts 1ton', 'SYSTEM');
INSERT INTO sustenance VALUES (2, 'Monster', 'test2');
INSERT INTO sustenance VALUES (3, 'MonsterEE½¢E‚ãEE¢ - Unleash the Beast', 'test2');
INSERT INTO sustenance VALUES (4, 'Redbull', 'test1');


--
-- TOC entry 2135 (class 0 OID 0)
-- Dependencies: 188
-- Name: sustenance_sustenance_id_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('sustenance_sustenance_id_seq', 4, true);


--
-- TOC entry 2081 (class 0 OID 73818)
-- Dependencies: 190
-- Data for Name: users; Type: TABLE DATA; Schema: public; Owner: -
--

INSERT INTO users VALUES ('test2', 'test2', 'James', 'May', 'vitplushealth@googlemail.com', 50, 1.8, 20, 'Very Active', 'Male');
INSERT INTO users VALUES ('test1', 'test1', 'Roderick', 'Davis', 'vitplushealth@googlemail.com', 70.299999999999997, 1.8, 20, 'Sedentary', 'Male');


--
-- TOC entry 2136 (class 0 OID 0)
-- Dependencies: 191
-- Name: weight_history_weight_history_id_seq; Type: SEQUENCE SET; Schema: public; Owner: -
--

SELECT pg_catalog.setval('weight_history_weight_history_id_seq', 6, true);


--
-- TOC entry 1914 (class 2606 OID 73831)
-- Name: activity_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY activity
    ADD CONSTRAINT activity_pkey PRIMARY KEY ("activityID");


--
-- TOC entry 1916 (class 2606 OID 73833)
-- Name: exercise_session_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY exercise_session
    ADD CONSTRAINT exercise_session_pkey PRIMARY KEY ("activityID");


--
-- TOC entry 1919 (class 2606 OID 73835)
-- Name: exercise_type_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY exercise_type
    ADD CONSTRAINT exercise_type_pkey PRIMARY KEY ("exerciseID");


--
-- TOC entry 1922 (class 2606 OID 73837)
-- Name: goal_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY goal
    ADD CONSTRAINT goal_pkey PRIMARY KEY (goal_id);


--
-- TOC entry 1924 (class 2606 OID 73839)
-- Name: group_membership_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY group_membership
    ADD CONSTRAINT group_membership_pkey PRIMARY KEY (membership_id);


--
-- TOC entry 1926 (class 2606 OID 73841)
-- Name: group_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY groups
    ADD CONSTRAINT group_pkey PRIMARY KEY (group_name);


--
-- TOC entry 1928 (class 2606 OID 73843)
-- Name: meal_sustenance_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY meal_sustenance
    ADD CONSTRAINT meal_sustenance_pkey PRIMARY KEY (id);


--
-- TOC entry 1931 (class 2606 OID 73845)
-- Name: primary key; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY past_goal
    ADD CONSTRAINT "primary key" PRIMARY KEY (goal_history_id);


--
-- TOC entry 1935 (class 2606 OID 73847)
-- Name: registered_meal_meal_sustenance_ID_key; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY registered_meal
    ADD CONSTRAINT "registered_meal_meal_sustenance_ID_key" UNIQUE ("meal_sustenance_ID");


--
-- TOC entry 1937 (class 2606 OID 73849)
-- Name: registered_meal_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY registered_meal
    ADD CONSTRAINT registered_meal_pkey PRIMARY KEY ("activityID");


--
-- TOC entry 1939 (class 2606 OID 73851)
-- Name: sustenance_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY sustenance
    ADD CONSTRAINT sustenance_pkey PRIMARY KEY (sustenance_id);


--
-- TOC entry 1941 (class 2606 OID 73853)
-- Name: user_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY users
    ADD CONSTRAINT user_pkey PRIMARY KEY (user_name);


--
-- TOC entry 1933 (class 2606 OID 73855)
-- Name: weight_history_pkey; Type: CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY past_weight
    ADD CONSTRAINT weight_history_pkey PRIMARY KEY (weight_history_id);


--
-- TOC entry 1929 (class 1259 OID 73856)
-- Name: fki_foreign key; Type: INDEX; Schema: public; Owner: -
--

CREATE INDEX "fki_foreign key" ON past_goal USING btree (goal_id);


--
-- TOC entry 1920 (class 1259 OID 73857)
-- Name: fki_group_name foriegn; Type: INDEX; Schema: public; Owner: -
--

CREATE INDEX "fki_group_name foriegn" ON goal USING btree (group_name);


--
-- TOC entry 1917 (class 1259 OID 73858)
-- Name: fki_type; Type: INDEX; Schema: public; Owner: -
--

CREATE INDEX fki_type ON exercise_session USING btree ("exerciseID");


--
-- TOC entry 1942 (class 2606 OID 73859)
-- Name: exercise_session_activityID_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY exercise_session
    ADD CONSTRAINT "exercise_session_activityID_fkey" FOREIGN KEY ("activityID") REFERENCES activity("activityID") ON DELETE CASCADE;


--
-- TOC entry 1951 (class 2606 OID 73864)
-- Name: foreign key; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY past_goal
    ADD CONSTRAINT "foreign key" FOREIGN KEY (goal_id) REFERENCES goal(goal_id);


--
-- TOC entry 1944 (class 2606 OID 73869)
-- Name: goal_user_name_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY goal
    ADD CONSTRAINT goal_user_name_fkey FOREIGN KEY (user_name) REFERENCES users(user_name) ON DELETE CASCADE;


--
-- TOC entry 1948 (class 2606 OID 73874)
-- Name: group_admin_user_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY groups
    ADD CONSTRAINT group_admin_user_fkey FOREIGN KEY (admin_user) REFERENCES users(user_name);


--
-- TOC entry 1946 (class 2606 OID 73879)
-- Name: group_membership_group_name_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY group_membership
    ADD CONSTRAINT group_membership_group_name_fkey FOREIGN KEY (group_name) REFERENCES groups(group_name) ON DELETE CASCADE;


--
-- TOC entry 1947 (class 2606 OID 73884)
-- Name: group_membership_user_name_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY group_membership
    ADD CONSTRAINT group_membership_user_name_fkey FOREIGN KEY (user_name) REFERENCES users(user_name);


--
-- TOC entry 1945 (class 2606 OID 73889)
-- Name: group_name foriegn; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY goal
    ADD CONSTRAINT "group_name foriegn" FOREIGN KEY (group_name) REFERENCES groups(group_name) ON DELETE SET NULL;


--
-- TOC entry 1949 (class 2606 OID 73894)
-- Name: meal_sustenance_meal_sustenance_ID_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY meal_sustenance
    ADD CONSTRAINT "meal_sustenance_meal_sustenance_ID_fkey" FOREIGN KEY ("meal_sustenance_ID") REFERENCES registered_meal("meal_sustenance_ID") ON DELETE CASCADE;


--
-- TOC entry 1950 (class 2606 OID 73899)
-- Name: meal_sustenance_sustenance_id_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY meal_sustenance
    ADD CONSTRAINT meal_sustenance_sustenance_id_fkey FOREIGN KEY (sustenance_id) REFERENCES sustenance(sustenance_id);


--
-- TOC entry 1953 (class 2606 OID 73904)
-- Name: registered_meal_activityID_fkey; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY registered_meal
    ADD CONSTRAINT "registered_meal_activityID_fkey" FOREIGN KEY ("activityID") REFERENCES activity("activityID") ON DELETE CASCADE;


--
-- TOC entry 1943 (class 2606 OID 73909)
-- Name: type; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY exercise_session
    ADD CONSTRAINT type FOREIGN KEY ("exerciseID") REFERENCES exercise_type("exerciseID");


--
-- TOC entry 1952 (class 2606 OID 73914)
-- Name: user name; Type: FK CONSTRAINT; Schema: public; Owner: -
--

ALTER TABLE ONLY past_weight
    ADD CONSTRAINT "user name" FOREIGN KEY (user_name) REFERENCES users(user_name);


-- Completed on 2015-04-14 22:46:29

--
-- PostgreSQL database dump complete
--

