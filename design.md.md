# Feature List
1.  **Highlight-to-Explain:** Select any text or code on a webpage to trigger a popup explanation.
2.  **Smart Sidebar:** A persistent sidebar that summarizes the current documentation page and lists key concepts.
3.  **Q&A Interface:** A chat interface within the sidebar to ask questions specifically about the current page's content.
4.  **Tech Stack Detection:** Automatically detects the framework/language of the documentation to prompt Gemini with the correct system instructions.

# Tech Stack
* **Frontend:** HTML5, CSS3, React (for the sidebar UI).
* **Extension Framework:** Chrome Extension Manifest V3.
* **AI Model:** Google Gemini Pro API (via AI Studio key).
* **Backend/Middleware:** Firebase Functions (for secure API key management and proxying requests).

# Process Flow
1.  **User Action:** User navigates to a documentation site and highlights a code snippet.
2.  **Capture:** The Content Script captures the selection + surrounding paragraph context.
3.  **Request:** Data is sent to the Background Service Worker.
4.  **Processing:** The Service Worker calls the Gemini API with a system prompt: *"You are an expert technical tutor. Explain this snippet in the context of [Page Title]."*
5.  **Response:** Gemini returns a concise explanation.
6.  **Display:** The Content Script injects a floating UI component (Tooltip) next to the highlighted text with the answer.
# ARCHITECTURE DIAGRAM
``` mermaid 
graph TD
    %% User Interaction Layer
    subgraph Browser_Client ["User's Browser (Chrome)"]
        UI["User Interface / Active Tab"] -- "1. Highlights Text" --> CS["Content Script"]
        UI -- "Opens Sidebar" --> SP["Side Panel (React UI)"]
        
        CS -- "2. Sends Text + Context" --> BSW["Background Service Worker"]
        SP -- "Sends User Query" --> BSW
    end

    %% External Processing Layer
    subgraph Cloud_Services ["Cloud / AI Services"]
        BSW -- "3. API Request (JSON)" --> GM["Google Gemini Pro API"]
        GM -- "4. Context-Aware Response" --> BSW
    end

    %% Response Cycle
    BSW -- "5. Returns Explanation" --> CS
    BSW -- "Returns Answer" --> SP
    
    %% Styling
    classDef browser fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef cloud fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    
    class UI,CS,SP,BSW browser;
    class GM cloud;
```