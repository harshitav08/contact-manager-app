# contact-manager-app
MERN stack Contact Manager web application project
backend/
 ├── models/
 │   └── contact.js
 ├── routes/
 │   └── contactRoutes.js
 ├── .env
 ├── server.js
 └── package.json
server.js 
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const contactRoutes = require('./routes/contactRoutes');

const app = express();
app.use(cors());
app.use(express.json());

mongoose.connect(process.env.MONGO_URI, {
    useNewUrlParser: true,
    useUnifiedTopology: true
}).then(() => console.log("MongoDB connected"))
  .catch(err => console.error(err));

app.use('/api/contacts', contactRoutes);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
.env 
MONGO_URI=your_mongodb_connection_string
models / contact.js
const mongoose = require('mongoose');

const contactSchema = new mongoose.Schema({
    name: { type: String, required: true },
    email: { type: String, required: true },
    phone: { type: String, required: true }
});

module.exports = mongoose.model('Contact', contactSchema);
routes/contactRoutes.js
const express = require('express');
const router = express.Router();
const Contact = require('../models/contact');

// Get all contacts
router.get('/', async (req, res) => {
    try {
        const contacts = await Contact.find();
        res.json(contacts);
    } catch (err) {
        res.status(500).json({ message: err.message });
    }
});

// Add a new contact
router.post('/', async (req, res) => {
    const { name, email, phone } = req.body;
    const contact = new Contact({ name, email, phone });
    try {
        const newContact = await contact.save();
        res.status(201).json(newContact);
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
});

// Update a contact
router.put('/:id', async (req, res) => {
    try {
        const updatedContact = await Contact.findByIdAndUpdate(req.params.id, req.body, { new: true });
        res.json(updatedContact);
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
});

// Delete a contact
router.delete('/:id', async (req, res) => {
    try {
        await Contact.findByIdAndDelete(req.params.id);
        res.json({ message: "Contact deleted" });
    } catch (err) {
        res.status(400).json({ message: err.message });
    }
});

module.exports = router;
package.json
{
  "name": "contact-manager-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.0.3",
    "express": "^4.18.2",
    "mongoose": "^7.3.0"
  }
}
Frontend Code (React.js + Axios)

File structure:

frontend/
 ├── src/
 │   ├── App.js
 │   ├── index.js
 │   └── api.js
 ├── package.json
 └── .env

 src/api.js
 import axios from 'axios';

export default axios.create({
    baseURL: process.env.REACT_APP_API_URL || 'http://localhost:5000/api/contacts'
});
.env
REACT_APP_API_URL=http://localhost:5000/api/contacts
src/App.js
import React, { useState, useEffect } from 'react';
import api from './api';

function App() {
    const [contacts, setContacts] = useState([]);
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [phone, setPhone] = useState('');

    useEffect(() => {
        fetchContacts();
    }, []);

    const fetchContacts = async () => {
        const res = await api.get('/');
        setContacts(res.data);
    };

    const addContact = async () => {
        await api.post('/', { name, email, phone });
        setName('');
        setEmail('');
        setPhone('');
        fetchContacts();
    };

    const deleteContact = async (id) => {
        await api.delete(`/${id}`);
        fetchContacts();
    };

    return (
        <div style={{ padding: "20px" }}>
            <h2>Contact Manager</h2>
            <input type="text" placeholder="Name" value={name} onChange={(e) => setName(e.target.value)} />
            <input type="email" placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} />
            <input type="text" placeholder="Phone" value={phone} onChange={(e) => setPhone(e.target.value)} />
            <button onClick={addContact}>Add Contact</button>
            <ul>
                {contacts.map(contact => (
                    <li key={contact._id}>
                        {contact.name} - {contact.email} - {contact.phone} 
                        <button onClick={() => deleteContact(contact._id)}>Delete</button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default App;
src/index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
package.json
{
  "name": "contact-manager-frontend",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "axios": "^1.4.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1"
  },
  "scripts": {
    "start": "react-scripts start"
  }
}
