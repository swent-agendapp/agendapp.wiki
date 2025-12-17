Agendapp Architecture

Android application for managing organizational calendars, events, employee schedules, and replacements using Clean Architecture + MVVM + Jetpack Compose.

⸻

Layered Architecture

graph TB
    subgraph "Presentation Layer"
        UI[UI Components<br/>Jetpack Compose]
        VM[ViewModels]
    end
    
    subgraph "Domain Layer"
        MODEL[Domain Models<br/>Event, Organization, User]
        REPO_INTERFACE[Repository Interfaces]
    end
    
    subgraph "Data Layer"
        PROVIDER[Repository Providers]
        REPO_IMPL[Repository Implementations]
        FIREBASE[Firebase<br/>Remote Data]
        OBJECTBOX[ObjectBox<br/>Local Data]
        HYBRID[Hybrid<br/>Sync Logic]
    end
    
    UI --> VM
    VM --> REPO_INTERFACE
    REPO_INTERFACE --> PROVIDER
    PROVIDER --> REPO_IMPL
    REPO_IMPL --> FIREBASE
    REPO_IMPL --> OBJECTBOX
    REPO_IMPL --> HYBRID
    HYBRID --> FIREBASE
    HYBRID --> OBJECTBOX


⸻

Complete Data Flow: Screens → ViewModels → Repositories

Authentication Flow

graph LR
    SIGNIN[SignInScreen] --> SIGNIN_VM[SignInViewModel]
    SIGNIN_VM --> AUTH_REPO[AuthRepository]
    SIGNIN_VM --> USER_REPO[UserRepository]


⸻

Calendar & Events Flow

graph LR
    CAL[CalendarScreen] --> CAL_VM[CalendarViewModel]
    ADD[AddEventScreen] --> ADD_VM[AddEventViewModel]
    EDIT[EditEventScreen] --> EDIT_VM[EditEventViewModel]
    OVERVIEW[EventOverviewScreen] --> EO_VM[EventOverviewViewModel]
    
    CAL_VM --> EVENT_REPO[EventRepository]
    ADD_VM --> EVENT_REPO
    EDIT_VM --> EVENT_REPO
    EO_VM --> EVENT_REPO
    
    ADD_VM --> CAT_REPO[EventCategoryRepository]
    EDIT_VM --> CAT_REPO


⸻

Organization Flow

graph LR
    ORG_LIST[OrganizationListScreen] --> ORG_VM[OrganizationViewModel]
    ADD_ORG[AddOrganizationScreen] --> ADDORG_VM[AddOrganizationViewModel]
    ORG_OV[OrganizationOverviewScreen] --> ORGOV_VM[OrganizationOverviewViewModel]
    
    ORG_VM --> ORG_REPO[OrganizationRepository]
    ORG_VM --> SEL_ORG_REPO[SelectedOrganizationRepository]
    ADDORG_VM --> ORG_REPO
    ORGOV_VM --> ORG_REPO
    ORGOV_VM --> USER_REPO[UserRepository]


⸻

Replacement Flow

graph LR
    REPL_EMP[ReplacementEmployeeFlow] --> REPL_VM[ReplacementEmployeeViewModel]
    REPL_ORG[ReplacementOrganizeScreen] --> REPLO_VM[ReplacementOrganizeViewModel]
    REPL_PEND[ReplacementPendingListScreen] --> REPL_VM
    REPL_UP[ReplacementUpcomingListScreen] --> REPL_VM
    
    REPL_VM --> REPL_REPO[ReplacementRepository]
    REPLO_VM --> REPL_REPO
    REPL_VM --> EVENT_REPO[EventRepository]
    REPLO_VM --> EVENT_REPO


⸻

Invitation Flow

graph LR
    INV_OV[InvitationOverviewScreen] --> INV_VM[InvitationOverviewViewModel]
    CREATE_INV[CreateInvitationScreen] --> CINV_VM[CreateInvitationViewModel]
    USE_INV[UseInvitationScreen] --> UINV_VM[UseInvitationViewModel]
    
    INV_VM --> INV_REPO[InvitationRepository]
    CINV_VM --> INV_REPO
    UINV_VM --> INV_REPO
    UINV_VM --> ORG_REPO[OrganizationRepository]


⸻

Profile, Settings & Utilities Flow

graph LR
    PROF[ProfileScreen] --> PROF_VM[ProfileViewModel]
    HOUR[HourRecapScreen] --> HOUR_VM[HourRecapViewModel]
    MAP[MapScreen] --> MAP_VM[MapViewModel]
    CAT[EditCategoryScreen] --> CAT_VM[EditCategoryViewModel]
    
    PROF_VM --> AUTH_REPO[AuthRepository]
    PROF_VM --> USER_REPO[UserRepository]
    
    HOUR_VM --> EVENT_REPO[EventRepository]
    HOUR_VM --> USER_REPO
    HOUR_VM --> ORG_REPO[OrganizationRepository]
    
    MAP_VM --> MAP_REPO[MapRepository]
    MAP_VM --> LOC_REPO[LocationRepository]
    
    CAT_VM --> CAT_REPO[EventCategoryRepository]


⸻

Data Layer Architecture

Event Repository Pattern

graph TB
    VM[ViewModels] --> INTERFACE[EventRepository Interface]
    
    INTERFACE --> PROVIDER[EventRepositoryProvider<br/>Singleton]
    
    PROVIDER --> HYBRID[EventRepositoryHybrid<br/>Default Implementation]
    
    HYBRID --> FIREBASE[EventRepositoryFirebase<br/>Remote Storage]
    HYBRID --> LOCAL[EventRepositoryLocal<br/>ObjectBox Storage]
    
    FIREBASE --> FIRESTORE[(Cloud Firestore)]
    LOCAL --> OBJECTBOX[(ObjectBox Database)]


⸻

Storage Strategies by Domain

graph LR
    subgraph "Domain Areas"
        EVENT[Event]
        ORG[Organization]
        USER[User]
        REPL[Replacement]
        INV[Invitation]
        CAT[Category]
        MAP[Map]
    end
    
    subgraph "Storage Strategies"
        HYB[Hybrid<br/>Sync]
        FB[Firebase<br/>Remote]
        LOC[Local<br/>ObjectBox]
    end
    
    EVENT --> HYB
    ORG -.-> FB
    ORG -.-> LOC
    USER -.-> FB
    USER -.-> LOC
    REPL -.-> FB
    REPL -.-> LOC
    INV -.-> FB
    INV -.-> LOC
    CAT -.-> FB
    CAT -.-> LOC
    MAP -.-> FB
    MAP -.-> LOC