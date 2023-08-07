<!DOCTYPE html>
<html>
<head>
  <title>DASH MPD Checker</title>
</head>
<body>
  <h1>DASH MPD Checker</h1>
  <p>
    The DASH MPD Checker is a Python script that allows you to check DASH (Dynamic Adaptive Streaming over HTTP)
    media presentation description (MPD) files and their corresponding chunk URLs. The script provides various
    functionalities to validate DASH content and retrieve essential information about audio and video chunks.
  </p>

  <h2>Prerequisites</h2>
  <ul>
    <li>Python 3.x</li>
    <li>XML ElementTree module</li>
  </ul>

  <h2>Installation</h2>
  <ol>
    <li>Clone the repository to your local machine.</li>
    <li>Install the required Python packages:</li>
  </ol>
  <pre><code>pip install xml.etree.ElementTree</code></pre>

  <h2>Usage</h2>
  <ol>
    <li>Navigate to the project directory and run the script:</li>
  </ol>
  <pre><code>python dash_checkerv2.py</code></pre>
  <p>The script will display a menu with the following options:</p>
  <ul>
    <li><strong>Check URL Chunk:</strong> Check if a specific URL is a valid chunk URL.</li>
    <li>
      <strong>Total Number of Chunks and Range:</strong> Display the total number of audio and video chunks,
      along with their start and end times.
    </li>
    <li>
      <strong>Print Chunk URLs (saves the file in the same directory as the manifest):</strong> Generate an HTML
      file with all the chunk URLs.
    </li>
  </ul>
  <p>Follow the on-screen instructions and provide the required inputs as prompted.</p>

  <h2>Functions</h2>
  <ol>
    <li><code>check_url_chunk(url, manifest_path)</code><br>
      This function checks whether a given URL is a valid chunk URL by parsing the DASH MPD file and comparing
      the URL against the segment timeline.
    </li>
    <li><code>total_chunks(manifest_path)</code><br>
      This function calculates and returns the total number of audio and video chunks, along with their start
      and end times.
    </li>
    <li><code>print_chunk_urls(manifest_path)</code><br>
      This function generates an HTML file containing all the audio and video chunk URLs based on the given DASH
      MPD file.
    </li>
  </ol>

  <h2>XML Parsing</h2>
  <p>
    The script uses the XML ElementTree module to parse the DASH MPD files and extract the required information
    about the audio and video chunks. Please ensure that the XML files are well-formed and follow the DASH schema.
  </p>

  <h2>Contributions</h2>
  <p>
    Feel free to contribute to this project by submitting pull requests or reporting issues on the GitHub
    repository.
  </p>

  <h2>License</h2>
  <p>
    This project is licensed under the MIT License. See the <a href="https://github.com/your-username/dash-checker/blob/main/LICENSE">LICENSE</a>
    file for details.
  </p>

  <h2>About</h2>
  <p>
    This DASH MPD Checker script was created by Johny Nixon. You can contact me via johnynixon@gmail.com or find more
    projects on <a href="https://github.com/johnynixons">Your GitHub Profile</a>.
  </p>

  <p>
    We hope this script helps you validate DASH content and manage your multimedia streaming efficiently! If you
    have any questions or need assistance, feel free to reach out. Happy streaming!
  </p>
</body>
</html>
