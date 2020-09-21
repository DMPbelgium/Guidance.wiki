## 3 starting points

For each Member of DMPBelgium, there are 3 starting points available to harvest the DMP's (replace "UGent" with the organisation's short name in the database)

    https://dmponline.be/internal/exports/v01/organisations/UGent/projects.json
    https://dmponline.be/internal/exports/v01/organisations/UGent/updated_projects.json
    https://dmponline.be/internal/exports/v01/organisations/UGent/deleted_projects.json

Output is always provided as JSON, using JSONAPI <https://jsonapi.org/format/#document-structure> as a reference:

## all current projects: "projects.json"

Every night at 20:00 all projects available in that organisation are extracted from the database and a new datafile is created on a dedicated location https://dmponline.be/internal/exports/v01/organisations/:name/:year/:month/projects_:utc.json

    https://dmponline.be/internal/exports/v01/organisations/UGent/2020/02/projects_2020-02-09T19:00:10Z.json

Also, an alias is provided

    https://dmponline.be/internal/exports/v01/organisations/UGent/projects.json

The JSON header has an attribute `links.self` that exposes the canonical URI. 

The resulting output can be a large datastructure. Therefore, it will be spread over a number of pages.

The JSON header has attributes `links.prev` and `links.next` that exposes the canonical URIs. 




## all projects that changed since the last export: "updated_projects.json"

Every night all projects available in that organisation that have changed since the last export are extracted from the database and a new datafile is created on a dedicated location https://dmponline.be/internal/exports/v01/organisations/:name/:year/:month/updated_projects_:utc.json

  https://dmponline.be/internal/exports/v01/organisations/UGent/2020/02/updated_projects_2020-02-09T19:00:10Z.json

Also, an alias is provided

    https://dmponline.be/internal/exports/v01/organisations/UGent/updated_projects.json

The JSON header has an attribute `links.self` that exposes the canonical URI. 

The export routine maintains a registry of milestones, to be able to track changes across time. The export is triggered daily, but always refers to the last timestamp of the export. The resulting data file has an attribute `links.prev`, to allow your systems to track all changes through time.



## all projects that have been deleted: "deleted_projects.json"

Every night at 20:00 all projects that have been deleted are extracted from the database and a new datafile is created on a dedicated location 
https://dmponline.be/internal/exports/v01/organisations/:name/:year/:month/deleted_projects_:utc.json

  https://dmponline.be/internal/exports/v01/organisations/UGent/2020/02/deleted_projects_2020-02-09T19:00:10Z.json

Also, an alias is provided

    https://dmponline.be/internal/exports/v01/organisations/UGent/deleted_projects.json

The JSON header has an attribute `links.self` that exposes the canonical URI. 


Caveats: 

- deletion tracking only started in 2020. DMP's that have been permanently removed in the past, may be lacking.

- the plan is deleted, this datafile only contains the plan identifier and the timestamp of deletion


