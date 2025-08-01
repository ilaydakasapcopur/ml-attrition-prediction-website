<template>
 <!-- <div class="upload-container">
    <input type="file" @change="onFileChange" class="file-input" />
    <button @click="uploadFile" class="upload-button">Upload</button>
  </div> -->
  <div class="upload-section">
  <div class="upload-container">
    <div class="drop-area" @dragover.prevent @drop="onFileDropE">
      <p>Drag & Drop Excel File Here</p>
      <input type="file" ref="excelFileInput" @change="onFileChangeE" class="file-input" />
      <button @click="openFileInput('excel')" class="browse-button">Browse</button>
      <p v-if="excelfile" class="file-name">{{ excelfile.name }}</p>
    </div>
    <button @click="uploadExcelFile" :disabled="!excelfile" class="upload-button">Upload</button>
    <button @click="downloadExcelFile" v-if="excelDownloadUrl" class="download-button">Download Excel</button>
  </div>
  <div class="upload-container">
    <div class="drop-area" @dragover.prevent @drop="onFileDropC">
      <p>Drag & Drop CSV File Here</p>
      <input type="file" ref="csvFileInput" @change="onFileChangeC" class="file-input" />
      <button @click="openFileInput('csv')" class="browse-button">Browse</button>
      <p v-if="csvfile" class="file-name">{{ csvfile.name }}</p>
    </div>
    <button @click="uploadCsvFile" :disabled="!csvfile" class="upload-button">Upload</button>
    <button @click="downloadCsvFile" v-if="csvDownloadUrl" class="download-button">Download CSV</button>
  </div>
  </div>
  
  </template>
  
  <script>
  import axios from 'axios';
  
  export default {
    methods: {
      onFileChangeE(event) {
        this.excelfile = event.target.files[0];
      },
      onFileChangeC(event) {
        this.csvfile = event.target.files[0];
      },
      onFileDropE(event) {
      event.preventDefault();
      this.excelfile = event.dataTransfer.files[0];
    },
    onFileDropC(event) {
      event.preventDefault();
      this.csvfile = event.dataTransfer.files[0];
    },
    openFileInput(type) {
        if (type === 'excel') {
        this.$refs.excelFileInput.click();
      } else if (type === 'csv') {
        this.$refs.csvFileInput.click();
      }
    },
     async uploadExcelFile() {
        const formData = new FormData();
        formData.append('file', this.excelfile);
  
        // Replace 'API_ENDPOINT' with your actual API endpoint
       const response = await axios.post('API_ENDPOINT', formData)
          .then((res) => {
            console.log('File uploaded successfully:', res.data);
            // Handle success or perform additional actions
            this.excelDownloadUrl = response.data;
          })
          .catch((error) => {
            console.error('Error uploading file:', error);
            // Handle error or display a message to the user
          });
      },
     async uploadCsvFile() {
        const formData = new FormData();
        formData.append('file', this.csvfile);
  
        // Replace 'API_ENDPOINT' with your actual API endpoint
       const response = await axios.post('API_ENDPOINT', formData)
          .then((res) => {
            console.log('File uploaded successfully:', res.data);
            // Handle success or perform additional actions
            this.csvDownloadUrl = response.data;
          })
          .catch((error) => {
            console.error('Error uploading file:', error);
            // Handle error or display a message to the user
          });
      },
      downloadExcelFile() {
      // Assuming 'this.excelDownloadUrl' holds the download URL for the processed Excel file
      window.open(this.excelDownloadUrl, '_blank');
    },
    downloadCsvFile() {
      // Assuming 'this.csvDownloadUrl' holds the download URL for the processed CSV file
      window.open(this.csvDownloadUrl, '_blank');
    },
    },
    data() {
      return {
        excelfile: null,
        csvfile: null,
        excelDownloadUrl: null,
        csvDownloadUrl: null,
      };
    },
  };
  </script>
  <style>
  .upload-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-top: 20px;
  }
  
  .drop-area {
    border: 2px dashed #3498db;
    border-radius: 5px;
    padding: 20px;
    text-align: center;
    cursor: pointer;
  }
  
  .drop-area p {
    margin-bottom: 10px;
    font-size: 16px;
  }
  
  .file-input {
    display: none;
  }
  
  .browse-button {
    padding: 10px 20px;
    margin-top: 10px;
    background-color: #3498db;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.3s ease;
  }
  
  .browse-button:hover {
    background-color: #2980b9;
  }
  
  .upload-button {
    padding: 10px 20px;
    margin-top: 10px;
    background-color: #3498db;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.3s ease;
  }
  
  .upload-button:hover {
    background-color: #2980b9;
  }

  .file-name {
  margin-top: 10px;
  font-size: 14px;
  color: #333;
  }
  .upload-section {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
}

.upload-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 45%; /* Adjust as needed */
}
.download-button {
  padding: 10px 20px;
  margin-top: 10px;
  background-color: #27ae60;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.download-button:hover {
  background-color: #219f56;
}
  
  </style>