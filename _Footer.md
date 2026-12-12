sequencer.stop();

// save to SMF file
StandardMidiFileWriter writer = new StandardMidiFileWriter();
FileOutputStream outputStream = new FileOutputStream(new File(path, "saved.mid"));
writer.write(sequencer.getSequence(), 1, outputStream);
fos.flush();
fos.close();