<template>
  <div id="app">
    <header>
      <h1>{{ title }}</h1>
    </header>
    <main>
      <div v-if="loading">Loading MIME file...</div>
      <div v-else-if="error" class="error">Error: {{ error }}</div>
      <div v-else>
        <h2>Student Info</h2>
        <p>{{ displayData.student }}</p>

        <div v-for="(term, index) in courseHistory.Term" :key="index">
          <h3>{{ term.TermInfoData.SchoolYear }}</h3>
          <div v-for="(course, indexY) in term.Courses.Course" :key="indexY">
            <p>
              {{ course.SchoolCourseInfoData.CourseTitle }}
            </p>

            <p>
              Days absent:
              {{ course.MarkingPeriods?.MarkingPeriod?.DaysAbsent }}
            </p>
            <p>
              {{ course.MarkingPeriods?.MarkingPeriod.MarkData.Letter }}
              ({{ course.MarkingPeriods?.MarkingPeriod.MarkData.Perentage }}),
              {{ course.MarkingPeriods?.MarkingPeriod.MarkData.Narrative }}
            </p>

            <p>
              {{ course.SIF_ExtendedElements.SIF_ExtendedElement[2] }},
              {{ course.SIF_ExtendedElements.SIF_ExtendedElement[3] }}
            </p>

            <hr />
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import MimeParser from "emailjs-mime-parser";
import { XMLParser } from "fast-xml-parser";

export default {
  name: "App",
  data() {
    return {
      title: "PowerSchool Report Card",
      parsedData: {},
      studentInfo: {},
      courseHistory: {},
      displayData: {},
      loading: true,
      error: null,
    };
  },
  computed: {
    flattenedData() {
      return this.flattenObject(this.parsedData);
    },
  },
  methods: {
    flattenObject(obj, prefix = "") {
      const flattened = {};
      for (const key in obj) {
        const newKey = prefix ? `${prefix}.${key}` : key;
        if (
          typeof obj[key] === "object" &&
          obj[key] !== null &&
          !Array.isArray(obj[key])
        ) {
          Object.assign(flattened, this.flattenObject(obj[key], newKey));
        } else {
          flattened[newKey] = Array.isArray(obj[key])
            ? obj[key].join(", ")
            : obj[key];
        }
      }
      return flattened;
    },
  },
  async mounted() {
    try {
      const response = await fetch("/test.mime");
      if (!response.ok) {
        throw new Error(`Failed to load file: ${response.status}`);
      }

      const mimeText = await response.text();

      // Extract XML content manually since it's not base64 encoded
      const xmlStartIndex = mimeText.indexOf("<?xml");
      if (xmlStartIndex === -1) {
        throw new Error("No XML content found in MIME file");
      }

      // Extract everything from <?xml to the end (or to next boundary)
      let xmlContent = mimeText.substring(xmlStartIndex);

      // Remove any trailing MIME boundaries
      const endBoundary = xmlContent.indexOf("\n--education_mydata");
      if (endBoundary !== -1) {
        xmlContent = xmlContent.substring(0, endBoundary);
      }

      // Parse XML
      const xmlParser = new XMLParser();
      this.parsedData = xmlParser.parse(xmlContent.trim());
      // Load into variables
      this.studentInfo =
        this.parsedData.StudentRecordExchangeData.StudentDemographicRecord
          .StudentPersonalData || {};

      this.courseHistory =
        this.parsedData.StudentRecordExchangeData.StudentAcademicRecord
          .CourseHistory || {};

      console.log("courseHistory");
      console.log(this.courseHistory);

      const terms = ["Q1", "Q2", "Q3", "Q4", "Y1"];

      const grades = this.courseHistory.Term?.[0]?.Courses?.Course?.map(
        (course) => ({
          title: course.SchoolCourseInfoData.CourseTitle,
          grade: course.MarkingPeriods?.MarkingPeriod.MarkData.Letter,
          percentage: course.MarkingPeriods?.MarkingPeriod.MarkData.Perentage,
          narrative: course.MarkingPeriods?.MarkingPeriod.MarkData.Narrative,
        })
      );

      this.displayData = {
        student: `${this.studentInfo.Name.FirstName} ${this.studentInfo.Name.LastName}`,
        grades,
      };

      // console.log("parsedData");
      // console.log(this.parsedData);

      this.loading = false;
    } catch (err) {
      console.error("Error:", err);
      this.error = err.message;
      this.loading = false;
    }
  },
};
</script>

<style scoped>
#app {
  text-align: left;
  margin-top: 60px;
}

header h1 {
  color: #42b883;
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

main p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
  color: #333;
}

.data-table {
  margin: 0 auto;
  border-collapse: collapse;
  width: 90%;
  max-width: 800px;
  font-size: 0.8rem;
}

.data-table th,
.data-table td {
  border: 1px solid #ddd;
  padding: 4px 8px;
  text-align: left;
}

.data-table th {
  background-color: #f5f5f5;
  font-weight: bold;
}

.data-table tr:nth-child(even) {
  background-color: #f9f9f9;
}

.error {
  color: #d73a49;
  font-weight: bold;
}
</style>
