bash -lc cat > /mnt/data/Home.md <<'EOF'
# openCost Documentation

## Welcome to the openCost Wiki!

The **openCost project** aims to improve transparency in scholarly publishing costs by developing a technical infrastructure for the standardized recording, exchange, and open provision of publication cost data.

By enabling institutions to share information on publication costs in a structured and machine-readable format, openCost contributes to greater cost transparency at institutional, national, and international levels.

For further information about the project, please visit the [openCost project website](https://www.opencost.de/).

## Project Focus

### First Project Phase (2022–2025): Key Achievements

The first project phase focused on establishing the technical foundations for the standardized exchange and transparent provision of publication cost data.

Key achievements include:

- **Development of the openCost Exchange Format:** A standardized metadata schema for recording and exchanging publication costs, including article processing charges (APCs), costs associated with transformative agreements, and additional publication-related charges.
- **Implementation of an OAI-PMH interface:** Enabling the automated harvesting and querying of publication cost data by external services, such as aggregators and research funders.
- **Extension of the Electronic Journals Library (EZB):** Integration of functions for displaying expected Open Access publication costs and information on available funding options.

### Second Project Phase (2025–2028): Development Priorities

During its second project phase, openCost aims to further develop its existing infrastructure and expand its scope.

The main development priorities are:

- **Expansion of the openCost Exchange Format:** Extending the format to support additional publication types, such as books and conference proceedings, and further cost types, including those associated with Diamond Open Access. Development of an openCost validator and extension of OLAP server interfaces to support data analysis in external systems.
- **Development of the openCost Internal Format:** Creating a generic format to support institutions in implementing comprehensive local publication cost monitoring and information budgets.
- **Extension of the Electronic Journals Library (EZB):** Integration of information on Open Access agreements and development of a dashboard for evaluating Open Access business models and contracts using aggregated data from various sources.

These developments aim to further improve the interoperability, accessibility, and usability of publication cost data and support institutions in making informed financial decisions.

## About This Wiki

This wiki serves as the central documentation resource for the openCost Exchange Format and related technical components.

It provides both introductory information for users who are new to openCost and detailed technical documentation for developers and institutions interested in implementing the format.

Use the navigation sidebar to explore the available documentation.

## Contact and Contributions

Questions, feedback, and contributions are welcome!

For information on how to get involved or contact the project team, please refer to the **Contributing & Contact** section.

---

EOF
ls -l /mnt/data/Home.md

