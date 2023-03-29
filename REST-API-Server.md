# Introduction

- This documentation gives brief information about the WEBATOOL backend process and how the url get analyzed and returns the result.

## Install Nodejs

```
https://nodejs.org/en/download
```

## Environment Setup

- Create the subfolder named as backend/server in the WebAtool folder.
- open the subfolder in the vs code.
- create the folder according to the subdivision.

### Scans

### scansDetails

### utils

### db

### userModel

## Install Packages

```Javascript
npm install sequelize
npm install express
npm install nodemon
npm install mysql2
npm install cors
npm install passport.js
npm install passport-local
npm install bycrypt
npm install passport-jwt
```

## Create a Simple Express Server

- This is the simple express application.

```Javscript
import app from "./src/app";
const port = 8000;
app.get("/api", (req, res) => {
  res.send("App is running");
});
app.listen(port, () => {
  console.log(`Server is running on http://localhost:${port}`);
});

```

# Folder Structure & File Structure

- Mainly four folder are created as per requirement they are:-

- Scan
- ScanDetails
- utils
- db

# db

## db.js file

## db.ts

### What is Sequelize.js

- Sequelize is promise based node js ORM (object-relational-Mapper) tool which helps to work with relational databases such as MySql,Postgresql etc.

### follow the steps below for the connection of the sequelize with our database.

- We can configure the database connection by creating the instance of the Sequelize by providing connection parameters to the constructor, parameters like database name, username and password and option parameters like host and dialect. etc
- We can disable it by providing the logging option to false to the constructor of Sequelize while creating the instance.

```Javascript
import { Sequelize } from "sequelize";

const sequelize = new Sequelize("rapdb", "appdev", "dev123", {
  host: "localhost",
  dialect: "mysql",
  logging: false,
});
```

- Use the authenticate() instance method and implement error handling using try/catch blocks.

```Javascript
async function connect() {
  try {
    await sequelize.authenticate();
    console.log("Connection has been established successfully.");
  } catch (error) {
    console.error("Unable to connect to the database:", error);
  }
}
```

- Now, We have to synchronize our database and the sequelize
- Create the synDb() first invoke connect() method to check whether the connection has been established.

```Javascript
const synDb = () => {
  connect();
  sequelize
    .sync()
    .then(() => {
      console.log("Scan table created successfully!");
    })
    .catch((error) => {
      console.error("Unable to create table : ", error);
    });
};
```

- to call execute function

```Javascript
synDb();
```

- Now export the sequelize model.

```Javascript
export default sequelize;
```

## scanModel.ts

- Now import the sequelize from **db.js**.
- create the Model from the imported file.

### What is the Model ?

- A model is an abstraction that represents the table in your database. It tells several things about the entity it represents, such as the name of the table in the database and which column it has(and their data types)
- create row named **url** it will synchronize with database =.
- Note:- while using the sequelize model to connect with database. After declaring and initializing the row.
- it creates the **_id_** automatically while inserting the data.

```Javascript
import { DataTypes } from "sequelize";
import sequelize from "../db/db";

// By using define()
const ScanModel = sequelize.define("Scans", {
  // Model attributes are defined here
  url: {
    type: DataTypes.STRING,
    allowNull: false,
  },
});

export default ScanModel;

```

## scanServices.ts

- Import the created scanModel in the scanServices.js
- create the **class** named **ScanService** then create the required methods.
- The methods are **_getById(),getAll(),remove(),update(),create()_**.
- initiate the methods **asynchronously**.
- asynchronously because the sequelize methods such as **findByPk** etc are callback function.
- So this is why we have to use asynchronous function.
- **getById()** in this we have to find particular record from the database through api. so we use include:[].
- **getAll()** in this we get all the records. By using **find()**
- **remove** by using this method we delete the records from the database by using **destroy()**
- **update()** by using this method we can update the records from the database by using **update()**
- **create()** by using this method we create the records to the database.
- create the instance of the class by declaring **new** to the class.

```Javascript
import ScanModel from './scanModel'

const paginate = (query, { page, pageSize }) => {
  const offset = page * pageSize;
  const limit = pageSize;

  return {
    ...query,
    offset,
    limit,
  };
};

class ScanService {
  // instance method used with creating instance of class
  async getById(id: Number) {
    return await ScanModel.findByPk(Number(id), {
      include: ["ScanDetails"],
    });
  }

  async getAll(inputs: any) {
    // console.log('inputs', inputs)
    const { page, pageSize, search, field, sort } = inputs;
    let query: any;
    if (search) {
      query = {
        where: { url: search },
        offset: page,
        limit: pageSize,
        order: [[field, sort]],
      }
    } else {
      query = {
        offset: page,
        limit: pageSize,
        order: [[field, sort]],
      };
    }

    console.log('page, pageSize', page, pageSize, search)
    return await ScanModel.findAndCountAll(query);
  }

  async remove(id: Number) {
    return await ScanModel.destroy({
      where: {
        id: id,
      },
    });
  }

  async update(id: Number, url: any) {
    return await ScanModel.update(
      { url: url },
      {
        where: {
          id: id,
        },
      }
    );
  }

  async create(url: any, trans: any) {
    return await ScanModel.create({ url: url }, { transaction: trans });
  }
}

export default new ScanService();

```

## scanController.ts

- This file is nothing but handlers of the services of the rest api.
- now import the files which are given
- for the rest not consider about the analyzeUrl and scanDetailService we will get to know about this further.
- Now initiate the class named as ScanController.
- now initiate the methods such as **getScans** **createScans** **removeScans** **getScansById**
- initiate this methods **asynchronously** because we are calling the callback methods from scanServices.
- getScans() it takes req,res as parameter req means request get from the client either through the medium of **body** **headers** .
- res means response which we are sending the data to the client through api from the database.
- **getScans()** declare the const result get the data in it through the callback method.
- send the received data as response to the client.
- **createScans** it takes the url from the body parameter.
- Write the function asynchronously in **_try/catch_** block by using the **transaction** because for rollback and committing the script.
- pass the url in the **scanService.create(url, trans)** save the data in the database.
- pass the url in the imported function analyzer. For analyzing the Accessibility of the website. **analyzeUrl(url);**.
- create the object named as source in which it includes the scanId and results.
- We have to save the url id and it's accessibility result in another table called as **_scanDetails_**.
- Pass this created object source in create scanDetails.service().
- Now send the res.statusCode and res in the json formate to the client which includes the object of the message,success,data.
- If any error failure occurs catch that in the catch block throw the error.
- **removeScan** in this handler we use try/catch method. it takes req and res as an parameter in which we take the id from the **req.params** now we check through the if condition whether it is the integer and whether it is non negative number.
- After checking the integer type of the if we call **remove()** service method from the scanServices.js first we have to delete the record from the **_scanDetails_** table and then from the **_scan_** tables.
- **getScansById** in this handler we use try/catch method. it takes req and res as an parameter in which we take the id from the **req.params** now we check through the if condition whether it is the integer and whether it is non negative number.Now we use **getById()** service method then pass the id and get the value from the table.
```Javascript
import sequelize from "../db/db";
import analyzeUrl from "../utils/analyzeUrl";
import scanService from "./scanService";
import scanDetailService from "../scanDetails/scanDetailService";

export class ScanController {
  //  private scanService = new ScanService();
  //  private scanDetailService = new ScanDetailService();

  async getScans(req, res) {
    const result = await scanService.getAll(req.body);
    res.send(result);
  }

  async createScans(req, res) {
    const { url } = req.body;
    try {
      await sequelize.transaction(async (trans) => {
        const scanRow = await scanService.create(url, trans) as any;
        const results = await analyzeUrl(url);
        const source = { scanId: scanRow?.id, results: results };
        // scanDetails
        await scanDetailService.create(source, trans);
        res.status(201);
        res.json({
          success: true,
          data: { scanId: scanRow.id },
          message: "Created successfully",
        });
      });
    } catch (error) {
      res.status(404).json({
        success: false,
        error: error.message,
      });
    }
  }
  async removeScans(req, res) {
    const { id } = req.params;
    // Ensure a URL was provided.
    if (!Number.isInteger(Number(id))) {
      res.status(404);
      res.json({ success: false, error: "Id is not valid" });
      return;
    }
    try {
      // scandetails
      await scanDetailService.remove(id);
      await scanService.remove(id);
      res.sendStatus(204);
      // res.json({ success: true, message: "Deleted Successfully" });
    } catch (error) {
      res.status(404).json({
        success: false,
        error: error.message,
      });
    }
  }
  // async function updateScans(req, res) {
  //   const result = await update(req.params.id, req?.body?.url);
  //   res.send(result);
  // }
  async getScansById(req, res) {
    const { id } = req.params;
    // Ensure a URL was provided.
    if (!Number.isInteger(Number(id))) {
      res.status(404);
      res.json({ success: false, error: "Id is not valid" });
      return;
    }
    try {
      const result = await scanService.getById(id);
      if (result === null) {
        res
          .status(404)
          .json({ success: true, error: "Scan records not found" });
        return;
      }
      res.status(200);
      res.json({
        success: true,
        data: result,
        message: "fetched Successfully",
      });
    } catch (error) {
      res.status(404).json({
        success: false,
        error: error.message,
      });
    }
  }
}




```

## Server.ts

-

```Javascript
import app from "./src/app";

const port = 8000;

app.get("/api", (req, res) => {
  res.send("App is running");
});

app.listen(port, () => {
  console.log(`Server is running on http://localhost:${port}`);
});
```

## App.ts

```Javascript
import express from "express";
import routes from "./routes";
import cors from 'cors';
class App {
  myLogger(req, res, next) {
    console.log("LOGGED");
    next();
  }
  app = express();
  constructor() {
    this.app.use(express.json());
    this.app.use(this.myLogger);
    this.app.use(cors());
    this.app.use("/api", routes);
  }
}

export default new App().app;
```

## ScanRoutes.ts
-
```Javascript
import express from "express";

import scanRoutes from "./scans/scanRoute";
class Routes {
  routes = express.Router();
  constructor() {
    this.routes.use("/", scanRoutes);
  }
}
export default new Routes().routes;
```

# utils

## analyzeURl.ts

```Javascript code
import puppeteer from "puppeteer";
import { AxePuppeteer } from "@axe-core/puppeteer";

const analyzeUrl = async (url) => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.setBypassCSP(true);
  await page.goto(url);
  const results = await new AxePuppeteer(page).analyze();
  await page.close();
  await browser.close();
  return results;
};

export default analyzeUrl;

```

## middleware.ts

```Javascript code
import jwt from "jsonwebtoken";

export function verifyToken(req: any, res: any, next) {
  const token = req.headers?.authorization
    ? req.headers?.authorization.replace("Bearer ", "")
    : undefined;

  console.log("token", token);
  if (!token) {
    return res.status(401).send({ code: "401", error: "Unauthorized User" });
  }
  try {
    const decoded = jwt.verify(token, "top_secret");
    req.user = decoded;
  } catch (err) {
    return res.status(401).send({ code: "401", error: "Unauthorized User" });
  }
  return next();
}
```


## scanController.ts

- This file is nothing but handlers of the services of the rest api.
- now import the files which are given
- for the rest not consider about the analyzeUrl and scanDetailService we will get to know about this further.
- Now initiate the class named as ScanController.
- now initiate the methods such as **getScans** **createScans** **removeScans** **getScansById**
- initiate this methods **asynchronously** because we are calling the callback methods from scanServices.
- getScans() it takes req,res as parameter req means request get from the client either through the medium of **body** **headers** .
- res means response which we are sending the data to the client through api from the database.
- **getScans()** declare the const result get the data in it through the callback method.
- send the received data as response to the client.
- **createScans** it takes the url from the body parameter.
- Write the function asynchronously in **_try/catch_** block by using the **transaction** because for rollback and committing the script.
- pass the url in the **scanService.create(url, trans)** save the data in the database.
- pass the url in the imported function analyzer. For analyzing the Accessibility of the website. **analyzeUrl(url);**.
- create the object named as source in which it includes the scanId and results.
- We have to save the url id and it's accessibility result in another table called as **_scanDetails_**.
- Pass this created object source in create scanDetails.service().
- Now send the res.statusCode and res in the json formate to the client which includes the object of the message,success,data.
- If any error failure occurs catch that in the catch block throw the error.
- **removeScan** in this handler we use try/catch method. it takes req and res as an parameter in which we take the id from the **req.params** now we check through the if condition whether it is the integer and whether it is non negative number.
- After checking the integer type of the if we call **remove()** service method from the scanServices.js first we have to delete the record from the **_scanDetails_** table and then from the **_scan_** tables.
- **getScansById** in this handler we use try/catch method. it takes req and res as an parameter in which we take the id from the **req.params** now we check through the if condition whether it is the integer and whether it is non negative number.Now we use **getById()** service method then pass the id and get the value from the table.

```Javascript
import sequelize from "../db/db";
import analyzeUrl from "../utils/analyzeUrl";
import scanService from "./scanService";
import scanDetailService from "../scanDetails/scanDetailService";

export class ScanController {
  //  private scanService = new ScanService();
  //  private scanDetailService = new ScanDetailService();

  async getScans(req, res) {
    const result = await scanService.getAll(req.body);
    res.send(result);
  }

  async createScans(req, res) {
    const { url } = req.body;
    try {
      await sequelize.transaction(async (trans) => {
        const scanRow = await scanService.create(url, trans) as any;
        const results = await analyzeUrl(url);
        const source = { scanId: scanRow?.id, results: results };
        // scanDetails
        await scanDetailService.create(source, trans);
        res.status(201);
        res.json({
          success: true,
          data: { scanId: scanRow.id },
          message: "Created successfully",
        });
      });
    } catch (error) {
      res.status(404).json({
        success: false,
        error: error.message,
      });
    }
  }
  async removeScans(req, res) {
    const { id } = req.params;
    // Ensure a URL was provided.
    if (!Number.isInteger(Number(id))) {
      res.status(404);
      res.json({ success: false, error: "Id is not valid" });
      return;
    }
    try {
      // scandetails
      await scanDetailService.remove(id);
      await scanService.remove(id);
      res.sendStatus(204);
      // res.json({ success: true, message: "Deleted Successfully" });
    } catch (error) {
      res.status(404).json({
        success: false,
        error: error.message,
      });
    }
  }
  // async function updateScans(req, res) {
  //   const result = await update(req.params.id, req?.body?.url);
  //   res.send(result);
  // }
  async getScansById(req, res) {
    const { id } = req.params;
    // Ensure a URL was provided.
    if (!Number.isInteger(Number(id))) {
      res.status(404);
      res.json({ success: false, error: "Id is not valid" });
      return;
    }
    try {
      const result = await scanService.getById(id);
      if (result === null) {
        res
          .status(404)
          .json({ success: true, error: "Scan records not found" });
        return;
      }
      res.status(200);
      res.json({
        success: true,
        data: result,
        message: "fetched Successfully",
      });
    } catch (error) {
      res.status(404).json({
        success: false,
        error: error.message,
      });
    }
  }
}

```

## scanModel.ts

- We have discussed about the model before. So now create the our scan table Model named as **ScanModel**.
- declare the **url** attribute and declare it's type.

```Javascript
import { DataTypes } from "sequelize";
import sequelize from "../db/db";

// By using define()
const ScanModel = sequelize.define("Scans", {
  // Model attributes are defined here
  url: {
    type: DataTypes.STRING,
    allowNull: false,
  },
});

export default ScanModel;

```

## scanRoute.ts

```Javascript
import express from "express";
import { verifyToken } from "../utils/middlewares";
import { ScanController } from "./scanController";

class ScanRouter {
  scanController = new ScanController();
  scanRoutes = express.Router();
  constructor() {
    this.scanRoutes.post("/scans", verifyToken, this.scanController.getScans);
    this.scanRoutes.post(
      "/scans/new",
      this.validUrl,
      this.scanController.createScans
    );

    this.scanRoutes.delete("/scans/:id", this.scanController.removeScans);

    // scanRoutes.put("/scans/:id", updateScans);

    this.scanRoutes.get("/scans/:id", this.scanController.getScansById);
  }

  validUrl(req: any, res: any, next: any) {
    // Ensure a URL was provided.
    const { url } = req.body;
    console.log(req.body);
    if (!url) {
      res.status(404);
      res.json({ success: false, error: "url is required" });
      return;
    }
    // Ensure the URL is valid.
    try {
      new URL(url);
    } catch (error) {
      res.status(400);
      res.json({ success: false, error: `Invalid URL` });
      return;
    }
    next();
  }
}
export default new ScanRouter().scanRoutes;

```

## scanService.ts

```Javascript
import ScanModel from './scanModel'

const paginate = (query, { page, pageSize }) => {
  const offset = page * pageSize;
  const limit = pageSize;

  return {
    ...query,
    offset,
    limit,
  };
};

class ScanService {
  // instance method used with creating instance of class
  async getById(id: Number) {
    return await ScanModel.findByPk(Number(id), {
      include: ["ScanDetails"],
    });
  }

  async getAll(inputs: any) {
    // console.log('inputs', inputs)
    const { page, pageSize, search, field, sort } = inputs;
    let query: any;
    if (search) {
      query = {
        where: { url: search },
        offset: page,
        limit: pageSize,
        order: [[field, sort]],
      }
    } else {
      query = {
        offset: page,
        limit: pageSize,
        order: [[field, sort]],
      };
    }

    console.log('page, pageSize', page, pageSize, search)
    return await ScanModel.findAndCountAll(query);
  }

  async remove(id: Number) {
    return await ScanModel.destroy({
      where: {
        id: id,
      },
    });
  }

  async update(id: Number, url: any) {
    return await ScanModel.update(
      { url: url },
      {
        where: {
          id: id,
        },
      }
    );
  }

  async create(url: any, trans: any) {
    return await ScanModel.create({ url: url }, { transaction: trans });
  }
}

export default new ScanService();

```

# scanDetails

## scanDetailModel.ts

```Javascript
import { DataTypes } from "sequelize";
import sequelize from "../db/db";
import ScanModel from "../scans/scanModel";


const scanDetailModel = sequelize.define("ScanDetails", {
  // model attributes
  results: {
    type: DataTypes.JSON,
    allowNull: false,
  },
  isRescan: {
    type: DataTypes.BOOLEAN,
  },
});

// console.log(scanDetailModel === sequelize.models.results); // true
// creates the
ScanModel.hasMany(scanDetailModel);
scanDetailModel.belongsTo(ScanModel);

export default scanDetailModel;

```

## scanDetailService.ts

```Javascript
import scanDetailModel from "./scanDetailModel";

class ScanDetailService {
  async update(id:Number, results:any) {
    return await scanDetailModel.update(
      { results: results },
      {
        where: { id: id },
      }
    );
  }

  async remove(scanId:any) {
    return await scanDetailModel.destroy({
      where: {
        ScanId: scanId,
      },
    });
  }

  async create(source:any, trans:any) {
    // here we get the parameter value as
    // the source which is passed from the scanController module
    return await scanDetailModel.create(
      {
        ScanId: source.scanId,
        results: source.results,
      },
      { transaction: trans }
    );
  }

  async getByScanId(scanId:any) {
    return await scanDetailModel.findAll({
      where: {
        ScanId: scanId,
      },
    });
  }
}

/* Region not need now

// async function getAll() {
//   return await scanDetailModel.findAll();
// }

// async function getById(id) {
//   return await scanDetailModel.findAll({
//     where: {
//       id: id,
//     },
//   });
// }
*/

export default new ScanDetailService;

```
